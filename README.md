# PiGit OS

The system a PiGit team server starts from: NixOS on
[SrvOS](https://github.com/nix-community/srvos), with PiGit's accounts agent,
as an image for each cloud.

Upload the image for your cloud to your own cloud account and start a server
from it. On its first boot the server claims itself in your Mission Control
console. It reads the link from the server's user data, or shows a code on
the server's console when there is none. Once an admin checks it and approves
it with a passkey, the accounts your team's policy gives are made on it.

PiGit never calls your cloud's API and never holds your cloud credentials.
The images hold nothing secret and nothing of any one workspace.

Status: proposal. Read [SPEC.md](SPEC.md). No image is published yet.

## License

Apache-2.0. See [LICENSE](LICENSE).
