# F@st 5566 Shell Access

> Prior to performing any of the following instructions, back-up your config.

## Files
* [bellyflop.xml](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.xml) maintains the mods necessary to enable _admin_ and _root_ SSH access. Passwords are kept at their defaults: `admin` and `acs`.
* [bellyflop.cfg](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.cfg) is the encoded and compressed version of [bellyflop.xml](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.xml) for the purpose of config restoration via the F@st 5566 web UI.

## Config Mods
The F@st 5566 default config file requires at least a single mod for SSH access. First, enable SSH access on the LAN interface for the _root_ user account. Second, optionally change the _root_ user account MD5/plaintext password.
### Enable SSH
```diff
Enables SSH access on the LAN interface.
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
### Change Password
Change the root user account password from `acs` to `root`.
```diff
<User uid="5">
	<Enable>true</Enable>
	<Login>root</Login>
-	<Password>77c1fdd80c91593ff851e71ae3865fcb</Password>
+	<Password>63a9f0ea7bb98050796b649e85481845</Password>
	<Language>en</Language>
	<Profiles element-count="2" new-id="3">
		<Profile uid="1">
			<Name>customer-admin</Name>
		</Profile>
		<Profile uid="2">
			<Name>any-external</Name>
		</Profile>
	</Profiles>
	<LocalAccess />
	<RemoteAccesses element-count="1" new-id="2">
		<RemoteAccess uid="1" Service="SSH">
			<Enabled>true</Enabled>
			<WiFiRestriction>ACCESS_DISABLE</WiFiRestriction>
			<LANRestriction>ACCESS_ENABLE_ALL</LANRestriction>
			<WANRestriction>ACCESS_DISABLE</WANRestriction>
			<MNGRestriction>ACCESS_DISABLE</MNGRestriction>
		</RemoteAccess>
	</RemoteAccesses>
</User>
```

## Restore Config
Using the web UI, restore the config with [bellyflop.cfg](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.cfg); When asked for a password, enter: `admin`.