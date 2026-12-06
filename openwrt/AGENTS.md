# Router Management Agent

## Environment
- Device: Google Router
- OS: OpenWrt
- Proxy manager: Passwall 2
- SSH host alias: router

## Execution
Execute remote commands using:
ssh router 'COMMAND'

Inspect the actual system first.
Use OpenWrt UCI when applicable.

## SSH key setup on macOS

1. Confirm the router's LAN address. Use `192.168.50.1` for this router. Use `192.168.1.1` only if a fresh OpenWrt router is actually reachable there.
2. Create a dedicated Ed25519 key. Reuse an existing `~/.ssh/openwrt` key or choose a new filename if one already exists.

   ```sh
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   ssh-keygen -t ed25519 -f ~/.ssh/openwrt
   ```

3. With approval, use the existing router login to install only the public key. Verify the router host key on first contact. The command keeps existing authorized keys, backs up the file before appending, and skips duplicate keys. [OpenWrt Dropbear documentation](https://openwrt.org/docs/guide-user/services/ssh/openssh_instead_dropbear)

   ```sh
   ssh -o BatchMode=no root@192.168.50.1 '
     set -e
     umask 077
     mkdir -p /etc/dropbear
     keys=/etc/dropbear/authorized_keys
     IFS= read -r key
     if [ -f "$keys" ] && grep -Fqx -e "$key" "$keys"; then
       chmod 600 "$keys"
       exit 0
     fi
     if [ -f "$keys" ]; then
       cp -p "$keys" "$keys.bak.$(date -u +%Y%m%dT%H%M%SZ)"
     fi
     printf "\n%s\n" "$key" >> "$keys"
     chmod 600 "$keys"
   ' < ~/.ssh/openwrt.pub
   ```

4. Open `nano ~/.ssh/config` and update or add the `router` entry. If the key has a passphrase, load it first with `/usr/bin/ssh-add --apple-use-keychain ~/.ssh/openwrt` so `BatchMode yes` can authenticate without prompts.

   ```sshconfig
   Host router
       HostName 192.168.50.1
       User root
       IdentityFile ~/.ssh/openwrt
       IdentitiesOnly yes
       BatchMode yes
       ConnectTimeout 5
   ```

5. Keep the existing login available and check the new alias in a second terminal with `ssh router 'id -u'`. Expect `0`. For interactive access, run `ssh router`.

## Safety rules
- Back up before modifying configs.
- Ask before making remote changes.
- Preserve the existing working VPN.
- Never expose credentials or secrets.
- No reboot or firmware upgrade
  without explicit approval.
- No firewall or network restart
  without explicit approval.
- Prepare a rollback plan.
- Tell the user which validations you plan to run and wait for their selection.
- Verify connectivity after changes.
- Keep a local changelog without secrets.

## Passwall2 Settings connection buttons

- Inspect the installed LuCI template at `/usr/lib/lua/luci/view/passwall2/global/status.htm`. Add or update individual targets in its `checks` table using a unique `id`, a display `label`, and the HTTPS `url`.
- Use the existing `connect_status` handler and individual card status. The Ping labels refer to HTTPS checks made by the router. For example, the 8.8.8.8 card checks `https://8.8.8.8/dns-query` over HTTPS.
- Preserve the live **Core** box, its `status_node` element, and its `index_status` polling. Keep individual checks clickable. **Ping All** should include each new connection card automatically, skip checks already in flight, and re-enable after all pending checks finish.
- Before a router edit, get approval and save a copy of the active template on the router. Stage the edit, swap the template atomically, and keep the original available for rollback. Refresh the Settings page to load template-only edits.
- Propose validation checks and wait for the user to select them. Template checks should confirm the target URLs, the Core box, and Ping All render. For button behavior, simulate requests to verify one request per card and re-enabling after success or failure. Run live HTTPS probes only with approval.
- Record the edit, checks performed, and router backup path in `CHANGELOG.md`. Restore the saved `status.htm` to the installed path for rollback. Check the installed template after a Passwall2 package update, which can overwrite the customization.

## Telegram SOCKS5

- Use the native **Passwall2 → Basic Settings → Socks Config** entry at `192.168.50.1:1080`. Telegram uses **SOCKS5** with the username and password blank. Switch VLESS nodes using the entry's **Socks Node** selector. The address and port stay the same.
- For a fresh setup, confirm TCP and UDP port `1080` are free and check whether enabling the SOCKS main switch would start other entries. Confirm the LAN can reach the router port and WAN input blocks it.
- Back up `/etc/config/passwall2`. Add a `socks` section named `socks_telegram` with `enabled=1`, `port=1080`, `bind_local=0`, `http_port=0`, `log=0`, `enable_autoswitch=0`, and `node` set to the chosen VLESS node. To reuse the working YouTube node, select its VLESS outbound from the shunt. Turn on the SOCKS main switch with `passwall2.@global[0].socks_enabled=1`, commit, and restart Passwall2 with approval.
- For approved checks, confirm Xray has a listener on port `1080`. `:::1080` can be a dual-stack listener. Confirm IPv4 access and Telegram HTTPS from a LAN computer using the command below. Confirm the original `127.0.0.1:1070` listener still works if present before the change. The user verifies Telegram in the app.

  ```sh
  curl --noproxy '' --socks5-hostname 192.168.50.1:1080 -I --max-time 10 https://telegram.org
  ```

- Roll back by removing just `socks_telegram`, restoring the previous SOCKS main-switch setting if no other entry depends on it, committing Passwall2, and restarting it. Record the backup and checks in `CHANGELOG.md`.
