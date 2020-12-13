# F@st 5566 Shell Access

> Prior to performing any of the following instructions, back-up your config.

## Files
* [bellyflop.xml](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.xml) maintains the mods necessary to enable _admin_ and _root_ SSH access.
* [bellyflop.cfg](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.cfg) is the encoded and compressed version of [bellyflop.xml](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.xml) for the purpose of config restoration via the F@st 5566 web UI.

## Config Mods
The F@st 5566 default config file requires a single mod to the _root_ and/or _admin_ user accounts for SSH access.
> SSH uses passwords stored in /etc/passwd
### Enable SSH
Enable SSH access on the LAN interface.
```diff
<RemoteAccesses element-count="1" new-id="2">
	<RemoteAccess uid="1" Service="SSH">
		<Enabled>true</Enabled>
		<WiFiRestriction>ACCESS_DISABLE</WiFiRestriction>
-		<LANRestriction>ACCESS_DISABLE</LANRestriction>
+		<LANRestriction>ACCESS_ENABLE_ALL</LANRestriction>
		<WANRestriction>ACCESS_DISABLE</WANRestriction>
		<MNGRestriction>ACCESS_DISABLE</MNGRestriction>
	</RemoteAccess>
</RemoteAccesses>
```

## Restore Config
Using the web UI, restore the config with [bellyflop.cfg](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.cfg); When asked for a password, enter: `admin`.