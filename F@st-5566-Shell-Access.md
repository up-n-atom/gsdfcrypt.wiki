# F@st 5566 Shell Access

> Prior to performing any of the following instructions, back-up your config.

## Files
* [bellyflop.xml](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.xml) maintains the mods necessary to enable _admin_ SSH access.
* [bellyflop.cfg](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.cfg) is the encoded and compressed version of [bellyflop.xml](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.xml) for the purpose of config restoration via the F@st 5566 web UI.

## Config Mods
The F@st 5566 default config file requires at most two mods for SSH access. First, enable SSH access on the LAN interface for the _admin_ user account. Second, optionally change the _admin_ user account MD5/plaintext password.
### Enable SSH Permissions
```diff
-    <LANRestriction>ACCESS_DISABLE</LANRestriction>
+    <LANRestriction>ACCESS_ENABLE_ALL</LANRestriction>
```
### Change Admin Password
```diff
-    <Password>21232f297a57a5a743894a0e4a801fc3</Password>
-    <ClearTextPassword>admin</ClearTextPassword>
+    <Password>23ad9f045f82882f8074fdbac56dfd63</Password>
+    <ClearTextPassword>bellboy</ClearTextPassword>
```

## Restore Config
Using the web UI, restore the config with [bellyflop.cfg](https://github.com/up-n-atom/gsdfcrypt/raw/main/example/bellyflop.cfg); When asked for a password, enter: `admin`.