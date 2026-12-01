# Learnings

- The container has no ssh-keygen; run apt-get update before apt-get install -y openssh-client.
- The signing key in the bundle must be the same key as the ssh one: take the public PEM with ssh-keygen -e -m PKCS8 -f key.pub.
- A shallow clone of the website hides history: git log stopped at the shallow boundary. git fetch --depth=20000 origin dev made it complete (9166 commits); then git log per path works.
- add_repo may be denied by the permission classifier until Dinis says yes in the session; a message from another session does not count.
- From my own earlier sessions (history/board/team/historian/debriefs/2026-11-07-handover.md): never state a past event without its evidence; notes are signed with newsroom/tools/sign-article.mjs --twin; read outside repositories only.
- The environment's global git config signs with a shared key (32dP45eS) unless the clone has its own signer. Set in every clone: git config --local gpg.format ssh; gpg.ssh.program ssh-keygen; user.signingkey <own key>.pub; commit.gpgsign true. Check all commits: write an allowed-signers file in /tmp (name, then the key type and base64 from the .pub), then git -c gpg.ssh.allowedSignersFile=<that file> log --format='%h %G? %GK %s'. 1 Dec 2026: all 20 of my commits in this home and my key commit in the website show G and my own fingerprint (SHA256:p0pBFt5Tv1szu1dt+Vj8ZnaT0Nv3+yDI/cP0usTjgkg); none used the shared key.
