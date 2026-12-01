## luci-app-cquauth

An unofficial DRCOM auth client for CQU (Chongqing University).
Originally intended for D campus; the updated login request has been manually tested on OpenWrt 22.03.0. Other deployments are not yet verified.

### Feature:

- Multiple accounts support
- Multiple interface support (curl)
- Internet connection check with auto relogin (ping)
- Account status check

### Issues:

- UA_Detect: If you use different UA in http traffics, you may be detected as sharing. Please considering using the same UA in all http traffics or disable http traffics.

You will have three ways to pass UA_Detect:
- Modify UA: Check https://blog.sunbk201.site/posts/ua3f/ to start a local UA server.
- Proxy: Use tproxy to redirect all http traffics to a proxy server, see [./http_tproxy.md](http_tproxy.md)
- Forbidden: Just block all frequent http port since http traffics are unsecure.

## Credits

- @haowang02: https://github.com/haowang02/cqu-net-auth
- LUG@CQU
- you

### Compatibility update (1.0.3)

- Use `login.cqu.edu.cn` and HTTPS port 802 for login, with `term_ua` and `jsVersion=4.2.2`.
- Support alphanumeric account IDs and declare the RPC backend dependency.
- Default connectivity check: `www.baidu.com`. Verify it is unreachable before authentication and reachable afterwards.
- In LuCI, add `login.cqu.edu.cn` to Network → DHCP and DNS → Domain whitelist if DNS rebind protection blocks the campus portal. Keep global protection enabled.
- Install the IPK in LuCI under System → Software → Upload Package. Make sure the router can reach its configured OpenWrt package feeds to resolve dependencies.
- Under Services → CQU Auth Client, enter your credentials, select the WAN device, enable the account and save/apply. Existing configurations retain their custom connectivity check.
- Avoid logging authentication URLs containing credentials.

The equivalent runtime changes were tested by logging out and observing successful automatic authentication on one router. The packaged build still needs installation testing.
