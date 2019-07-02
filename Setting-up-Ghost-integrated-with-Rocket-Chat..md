Welcome to the Ghost wiki!
This wiki will guide you to setup the Ghost version which is integrated with Rocket Chat and is meant for the Rocket Chat users.
### RC PRs, corresponding to Ghost PRs.
| Rocket.Chat        | Ghost           | Ghost-Admin  |
| ------------- |:-------------:| -----:|
| [Auth: PR2](https://github.com/shubhsherl/Rocket.Chat/pull/2)     | [Auth: PR1](https://github.com/shubhsherl/Ghost/pull/1) | [Auth: PR1](https://github.com/shubhsherl/Ghost-Admin/pull/1) |
| [Announcement: PR3](https://github.com/shubhsherl/Rocket.Chat/pull/3)     | [Announcement: PR2](https://github.com/shubhsherl/Ghost/pull/2) | [Announcement: PR2](https://github.com/shubhsherl/Ghost-Admin/pull/2) |
| [Discussion: PR4](https://github.com/shubhsherl/Rocket.Chat/pull/4)     | [Discussion: PR3](https://github.com/shubhsherl/Ghost/pull/3) | [Discussion: PR3](https://github.com/shubhsherl/Ghost-Admin/pull/3) |
| (Same as above) | [Collaboration: PR4](https://github.com/shubhsherl/Ghost/pull/4) | [Collaboration: PR4](https://github.com/shubhsherl/Ghost-Admin/pull/4) |
| [SyncDB: PR5](https://github.com/shubhsherl/Rocket.Chat/pull/5)| [SyncDB: PR5](https://github.com/shubhsherl/Ghost/pull/5) | [SyncDB: PR5](https://github.com/shubhsherl/Ghost-Admin/pull/5) |
| (No specific PR)| [Remove unnecessary API endpoints: PR6](https://github.com/shubhsherl/Ghost/pull/6) | [Clean Frontend: PR6](https://github.com/shubhsherl/Ghost-Admin/pull/6) |
|  [Get User from token: PR6](https://github.com/shubhsherl/Rocket.Chat/pull/5)| [Redefine roles: PR7](https://github.com/shubhsherl/Ghost/pull/7) | [Redefine roles: PR7](https://github.com/shubhsherl/Ghost-Admin/pull/7) |
### Install from Source
1. Setup Rocket Chat as instructed [here](https://rocket.chat/docs/developer-guides/quick-start/).
2. Setup Ghost as instructed [here](https://docs.ghost.org/install/source/).
3. Setup Ghost from Articles section in RC admin panel.
### Install Ghost locally
1. Follow [this](https://docs.ghost.org/install/local/), replace `ghost-cli` with `rc-ghost-cli`.

NPM packages for our version of ghost [rc_ghost](https://www.npmjs.com/package/rc_ghost) and [rc-ghost-cli](https://www.npmjs.com/package/rc-ghost-cli).