```
--- /opt/puppetlabs/bolt/lib/ruby/gems/2.5.0/gems/bolt-1.20.0/libexec/apply_catalog.rb.orig	2019-06-17 02:26:54.679190580 +0300
+++ /opt/puppetlabs/bolt/lib/ruby/gems/2.5.0/gems/bolt-1.20.0/libexec/apply_catalog.rb	2019-06-17 02:46:17.585196714 +0300
@@ -26,6 +26,10 @@
 # Avoid extraneous output
 Puppet[:report] = false
 
+# XXX begin hackpatch
+Puppet[:show_diff] = true
+# XXX end hackpatch
+
 # Make sure to apply the catalog
 Puppet[:noop] = args['_noop'] || false
 
```