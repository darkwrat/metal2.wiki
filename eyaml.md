https://github.com/voxpupuli/hiera-eyaml
- Поставить eyaml
```
/opt/puppetlabs/bolt/bin/gem install --user-install hiera-eyaml
```
- Зашифровать
```
~/.gem/ruby/2.5.0/bin/eyaml encrypt --pkcs7-private-key=/opt/eyamlkeys/private_key.pkcs7.pem --pkcs7-public-key=/opt/eyamlkeys/public_key.pkcs7.pem -s hello
```