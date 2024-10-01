# mautrix-meta (no delete)

Fork of mautrix-meta, but with deleting of messages deleted. Instead of a message getting deleted, the bridge will instead alert you that the other user has attempted to delete a message.

You can find a pushed Docker image ready to use here: https://hub.docker.com/r/dvcrn/matrix-meta-nodelete

This repo contains two bridges: mautrix-meta for Facebook Messenger and
mautrix-instagram for Instagram DMs. When setting up the Instagram bridge,
note the differences in setup instructions (different build script, different
docker tags, etc).

## Documentation
All setup and usage instructions are located on [docs.mau.fi]. Some quick links:

[docs.mau.fi]: https://docs.mau.fi/bridges/go/meta/index.html

* Facebook [Bridge setup](https://docs.mau.fi/bridges/go/setup.html?bridge=meta)
  (or [with Docker](https://docs.mau.fi/bridges/general/docker-setup.html?bridge=meta))
* Instagram [Bridge setup](https://docs.mau.fi/bridges/go/setup.html?bridge=instagram)
  (or [with Docker](https://docs.mau.fi/bridges/general/docker-setup.html?bridge=instagram))
* Basic usage: [Authentication](https://docs.mau.fi/bridges/go/meta/authentication.html)

### Features & Roadmap
[ROADMAP.md](ROADMAP.md) contains a general overview of what is supported by the bridge.

## Discussion
Matrix room: [#meta:maunium.net](https://matrix.to/#/#meta:maunium.net)
