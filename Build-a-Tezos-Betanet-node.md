# Notice

These directions are for a quick build of a betanet server. Nothing is done here to harden the security of the server. Since the tezos code is complex and communicating with potentially malicious peers, consider that anything on the server could be exposed or exploited.

This procedure is thoroughly tested on Debian 9.4. It is reported to work on Ubuntu 18.04 and 16.04 as well; look for special notes below though. It also works on MacOS 10.13.5 if you skip directly to the step for installing opam.

# Steps

Login to new Debian 9 system and update its base packages.

`ssh root@192.155.xxx.xxx`

`apt-get update`

`apt-get upgrade -y`

Create a user account for building and running tezos. The tezos is name is arbitray; pick your favorite. Just don't build and run services as root.

`adduser tezos`

`adduser tezos sudo`

`su - tezos`

If you are on Ubuntu 16, do this to be able to install bubblewrap and latest version of git. Everyone else, ignore this.

`sudo add-apt-repository ppa:ansible/bubblewrap`

`sudo add-apt-repository ppa:git-core/ppa`

`sudo apt-get update`

Install the system packages needed to start building tezos binaries. The actual build scripts will install more packages.

`sudo apt-get install -y patch unzip make gcc m4 git g++ aspcud bubblewrap curl`

(If you're on a Mac, you can start here.)

Install OPAM utility needed to build the OCaml code. Version 2.0.0~rc3 of opam is required. See https://opam.ocaml.org/blog/opam-2-0-0-rc3/ for alternative installation steps.