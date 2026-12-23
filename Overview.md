# Chrome Tunnel: project overview

Chrome Tunnel routes HTTP, HTTPS, and WebSocket traffic from local applications
through Chrome's network stack. This guide is for people exploring the code,
developing changes, or maintaining a fork.

The project combines a Node.js native-messaging host with a Manifest V3 Chrome
extension. The host accepts local HTTP proxy, HTTPS CONNECT, SOCKS5, and
WebSocket traffic on `127.0.0.1:8765`, then relays supported requests through
the extension so they use Chrome's network configuration. HTTPS is terminated
locally with a generated CA; PAC mode can fall back to `DIRECT`.

## Pages

- [[Code-Guide|Code guide]]: source-file responsibilities, request flow, and
  where to start when changing a behavior.
- [[Development-guide|Development guide]]: local prerequisites, dependency setup,
  tests, and a suggested development workflow.
- [[Architecture|Architecture]]: how the extension, native host, and protocol
  handlers fit together.
- [[Forking-&-contributing|Forking and contributing]]: keeping a personal
  fork, proposing changes, and project-specific privacy precautions.
- [[Security-Policy|Security policy]]: how to report a vulnerability privately.

For end-user installation and proxy configuration, start with the
[repository README](https://github.com/Amirmahmoud-Rashidi/Chrome-Tunnel/blob/main/README.md).
For functional bugs and pull requests, read the [contribution guide](https://github.com/Amirmahmoud-Rashidi/Chrome-Tunnel/blob/main/CONTRIBUTING.md).
