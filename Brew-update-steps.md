
```
git-archive-all -C ~/cwc/thoum ~/Desktop/zli-4.10.0.tar.gz # upload to tagged release
openssl sha256 ./zli-4.10.0.tar.gz
brew edit bastionzero/tap/zli # link the tarball from step 1, inject the sha256 into the correct field
PR to bastionzero/homebrew-tap
```