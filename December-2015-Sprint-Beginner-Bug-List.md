Edit this page to assign yourself to an issue and then again to add the pull request number, or notify @jfindlay or @Ch3ll in irc://irc.freenode.net/#salt-dev-training. (Use https://webchat.freenode.net/ if you are not setup with an IRC client.

The beginner items consist of replacing all `return False` statements in the `__virtual__` functions in the files named with `return (False, '<reason>')`, where `<reason>` is the reason the module cannot be loaded.  See [the documentation](https://docs.saltstack.com/en/latest/ref/modules/index.html#returning-error-information-from-virtual) for an example.

| Execution Module                     | Pull Request URL | Assignee(s) |
| ------------------------------------ | ---------------- | ----------- |
| salt/modules/alternatives.py         | #29351 | @jfindlay |
| salt/modules/apache.py               | #29352 | @brian_simons |
| salt/modules/aptpkg.py               | #29362 | @SyedAli |
| salt/modules/archive.py              | Done   | @SyedAli |
| salt/modules/at.py                   | #29368 | @SyedAli |
| salt/modules/augeas_cfg.py           | #29355 | @spuder |
| salt/modules/aws_sqs.py              | #29368 | @syedali |
| salt/modules/bamboohr.py             | #29432 | @brendan-rius |
| salt/modules/bigip.py                | #29878 | @abednarik |
| salt/modules/bluez.py                | #29668 | @abednarik |
| salt/modules/boto_asg.py             | Done   | |
| salt/modules/boto_cfn.py             | #29368 | @syedali |
| salt/modules/boto_cloudwatch.py      | #28624 | @hyn-salt |
| salt/modules/boto_dynamodb.py        | #29368 | @syedali |
| salt/modules/boto_ec2.py             | #29415 | @michaelcoyote |
| salt/modules/boto_elasticache.py     | #29368 | @sysedali |
| salt/modules/boto_elb.py             | #29436 | @michaelcoyote |
| salt/modules/boto_iam.py             | Done   | |
| salt/modules/boto_kms.py             | Done   | |
| salt/modules/boto_lambda.py          | #29910 | @abednarik |
| salt/modules/boto_rds.py             | Done   | |
| salt/modules/boto_route53.py         | Done   | |
| salt/modules/boto_secgroup.py        | Done   | |
| salt/modules/boto_sns.py             | Done   | |
| salt/modules/boto_sqs.py             | Done   | |
| salt/modules/boto_vpc.py             | Done   | |
| salt/modules/brew.py                 | Done   | |
| salt/modules/bridge.py               | Done   | |
| salt/modules/bsd_shadow.py           | #29848 | @abednarik |
| salt/modules/cassandra_cql.py        | #29671 | @abednarik |
| salt/modules/cassandra.py            | #29672 | @abednarik |
| salt/modules/chassis.py              | #29879 | @abednarik |
| salt/modules/chef.py                 | #29354 | @spuder |
| salt/modules/chocolatey.py           | #29356 | @spuder |
| salt/modules/cloud.py                | #29663 | @abednarik |
| salt/modules/cpan.py                 | #29357 | @carsonoid|
| salt/modules/cron.py                 | #29360 | @indrgun |
| salt/modules/cyg.py                  | #29911 | @abednarik |
| salt/modules/darwin_pkgutil.py       | #29913 | @abednarik |
| salt/modules/darwin_sysctl.py        | #29849 | @abednarik |
| salt/modules/ddns.py                 | #29677 | @abednarik |
| salt/modules/deb_apache.py           | #29679 | @abednarik |
| salt/modules/debbuild.py             | #29927 | @abednarik |
| salt/modules/debconfmod.py           | #29928 | @abednarik |
| salt/modules/debian_ip.py            | #29929 | @abednarik |
| salt/modules/debian_service.py       | #29930 | @abednarik |
| salt/modules/deb_postgres.py         | #29680 | @abednarik |
| salt/modules/dig.py                  | #29898 | @abednarik |
| salt/modules/disk.py                 | #29361 | @daveneeley |
| salt/modules/dnsmasq.py              | Done   | |
| salt/modules/dockerio.py             | Done   | |
| salt/modules/dockcompose.py          | #29955 | @abednarik |
| salt/modules/dpkg.py                 | #29824 | @abednarik |
| salt/modules/drac.py                 | | @pullit |
| salt/modules/dsc.py                  | #29956 | @abednarik |
| salt/modules/dracr.py                | | @pullit |
| salt/modules/ebuild.py               | | |
| salt/modules/eix.py                  | | |
| salt/modules/elasticsearch.py        | #29358 | @spuder |
| salt/modules/eselect.py              | | |
| salt/modules/esxi.py                 | #29974 | @abednarik |
| salt/modules/etcd_mod.py             | #29975 | @abednarik |
| salt/modules/extfs.py                | | |
| salt/modules/file.py                 | | |
| salt/modules/firewalld.py            | | |
| salt/modules/freebsdpkg.py           | | |
| salt/modules/freebsdkmod.py          | #29802 | @abednarik |
| salt/modules/freebsdjaile.py         | #29822 | @abednarik |
| salt/modules/freebsdports.py         | #29823 | @abednarik |
| salt/modules/freebsd_sysctl.py       | #29821 | @abednarik |
| salt/modules/gentoolkitmod.py        | | |
| salt/modules/gentoo_service.py       | #29844 | @abednarik |
| salt/modules/github.py               | #29845 | @abednarik |
| salt/modules/glance.py               | | |
| salt/modules/gnomedesktop.py         | | |
| salt/modules/gpg.py                  | #30023 | @abednarik |
| salt/modules/groupadd.py             | | |
| salt/modules/grub_legacy.py          | | |
| salt/modules/guestfs.py              | | |
| salt/modules/hadoop.py               | | |
| salt/modules/haproxyconn.py          | | |
| salt/modules/htpasswd.py             | | |
| salt/modules/ilo.py                  | | |
| salt/modules/influx.py               | | |
| salt/modules/infoblox.py             | #29979 | Qabednarik |
| salt/modules/ipset.py                | | |
| salt/modules/iptables.py             | | |
| salt/modules/iwtools.py              | #29981 | Qabednarik |
| salt/modules/jenkins.py              | #29847 | @abednarik |
| salt/modules/junos.py                | #29378 | @Darien |
| salt/modules/kerberos.py             | | |
| salt/modules/keyboard.py             | | |
| salt/modules/keystone.py             | | |
| salt/modules/launchctl.py            | | |
| salt/modules/layman.py               | | |
| salt/modules/ldapmod.py              | #30000 | @abednarik |
| salt/modules/linux_acl.py            | | |
| salt/modules/linux_ip.py             | #30001 | @abednarik |
| salt/modules/linux_lvm.py            | | |
| salt/modules/linux_sysctl.py         | | |
| salt/modules/locate.py               | | |
| salt/modules/logadm.py               | | |
| salt/modules/logrotate.py            | | |
| salt/modules/lvs.py                  | | |
| salt/modules/lxc.py                  | #29695 | @abednarik|
| salt/modules/mac_group.py            | | |
| salt/modules/macports.py             | | |
| salt/modules/mac_user.py             | | @Darien |
| salt/modules/makeconf.py             | | |
| salt/modules/mdadm.py                | | |
| salt/modules/marathon.py             | #29704 | @abednarik |
| salt/modules/memcached.py            | #29877 | @abednarik |
| salt/modules/mod_random.py           | #29705 | @abednarik |
| salt/modules/mongodb.py              | | |
| salt/modules/monit.py                | | |
| salt/modules/moosefs.py              | | |
| salt/modules/mount.py                | | @dn3ff |
| salt/modules/mssql.py                | | |
| salt/modules/munin.py                | | |
| salt/modules/mysql.py                | | |
| salt/modules/nagios.py               | | |
| salt/modules/netaddress.py           | #30024 | @abednarik |
| salt/modules/netbsdservice.py        | | |
| salt/modules/netbsd_sysctl.py        | #30009 | @abednarik |
| salt/modules/netscaler.py            | | |
| salt/modules/network.py              | | |
| salt/modules/nfs3.py                 | | |
| salt/modules/nftables.py             | | |
| salt/modules/nginx.py                | | @animcogn |
| salt/modules/nova.py                 | #30010 | @abednarik |
| salt/modules/nspawn.py               | #30011 | @abednarik |
| salt/modules/omapi.py                | #30012 | @abednarik |
| salt/modules/openbsdpkg.py           | #29868 | @abednarik |
| salt/modules/openbsdrcctl.py         | #30040 | @abednarik |
| salt/modules/openbsdservice.py       | #30039 | @abednarik |
| salt/modules/openstack_config.py     | | |
| salt/modules/openbsd_sysctl.py       | #29869 | @abednarik |
| salt/modules/opkg.py                 | #30136 | @abednarik |
| salt/modules/oracle.py               | #30135 | @abednarik |
| salt/modules/osquery.py              | #30137 | @abednarik |
| salt/modules/osxdesktop.py           |  | |
| salt/modules/pacman.py               | #29801 | @abednarik |
| salt/modules/pam.py                  | #30058 | @abednari |
| salt/modules/parted.py               | #30057 | @abednarik |
| salt/modules/pecl.py                 | #30105 | @abednarik |
| salt/modules/pkgin.py                | #30085 | @abednarik |
| salt/modules/pkgng.py                | #29899 | @abednarik |
| salt/modules/pkgutil.py              | #29900 | @abednarik |
| salt/modules/portage_config.py       | #29696 | @abednarik |
| salt/modules/postfix.py              | #29478 | @tbaker57 |
| salt/modules/postgres.py             | | @michaelcoyote |
| salt/modules/poudriere.py            | | @michaelcoyote |
| salt/modules/powerpath.py            | | @michaelcoyote |
| salt/modules/ps.py                   | #29478 | @tbaker57 |
| salt/modules/puppet.py               | | |
| salt/modules/pw_user.py              | #29478 | @tbaker57 |
| salt/modules/pw_group.py             | #30122 | @abednarik |
| salt/modules/qemu_img.py             | | |
| salt/modules/qemu_nbd.py             | | |
| salt/modules/quota.py                | #29478 | @tbaker57 |
| salt/modules/rallydev.py             | | |
| salt/modules/rbenv.py                | | |
| salt/modules/rdp.py                  | #29373 | @daveneeley |
| salt/modules/redismod.py             | | |
| salt/modules/reg.py                  | | |
| salt/modules/rest_package.py         | | |
| salt/modules/rest_service.py         | | |
| salt/modules/rh_ip.py                | #29478 | @tbaker57 |
| salt/modules/rh_service.py           | #29454 | @jfindlay |
| salt/modules/riak.py                 | | |
| salt/modules/rpmbuild.py             | | |
| salt/modules/rpm.py                  | | |
| salt/modules/saltcloudmod.py         | | |
| salt/modules/selinux.py              | #29377 | @AsocPro |
| salt/modules/sensors.py              | #29370 | @AsocPro |
| salt/modules/serverdensity_device.py | #29374 | @AsocPro |
| salt/modules/service.py              | #29363 | @AsocPro |
| salt/modules/smartos_imgadm.py       | | |
| salt/modules/smartos_virt.py         | | |
| salt/modules/smartos_vmadm.py        | | |
| salt/modules/smbios.py               | | |
| salt/modules/smf.py                  | | |
| salt/modules/smtp.py                 | #29366 | @AsocPro |
| salt/modules/softwareupdate.py       | #29958 | @abednarik |
| salt/modules/solarisips.py           | | |
| salt/modules/solarispkg.py           | #29897 | @abeednarik |
| salt/modules/solaris_shadow.py       | #29872 | @abednarik |
| salt/modules/solaris_user.py         | #29873 | @abednarik |
| salt/modules/solr.py                 | | |
| salt/modules/splunk.py               | #29896 | @abednarik |
| salt/modules/splunk_search.py        | Done   | |
| salt/modules/sqlite3.py              | | |
| salt/modules/ssh_package.py          | | |
| salt/modules/ssh.py                  | #29359 | @slupers|
| salt/modules/ssh_service.py          | #29478 | @tbaker57 |
| salt/modules/status.py               | | |
| salt/modules/stormpath.py            | | |
| salt/modules/sudo.py                 | | |
| salt/modules/svn.py                  | | |
| salt/modules/sysbench.py             | | |
| salt/modules/sysrc.py                | | |
| salt/modules/systemd.py              | | |
| salt/modules/system_profiler.py      | #29793 | @abednarik |
| salt/modules/system.py               | #29792 | @abednarik |
| salt/modules/test_virtual.py         | #29791 | @abednarik |
| salt/modules/timezone.py             | | |
| salt/modules/tls.py                  | | |
| salt/modules/tomcat.py               | #29478 | @tbaker57 |
| salt/modules/trafficserver.py        | #29865 | @abednarik |
| salt/modules/tuned.py                | #29865 | |
| salt/modules/twilio_notify.py        | | |
| salt/modules/upstart.py              | | |
| salt/modules/useradd.py              | #29478 | @tbaker57 |
| salt/modules/uwsgi.py                | | |
| salt/modules/varnish.py              | | |
| salt/modules/vbox_guest.py           | | |
| salt/modules/virt.py                 | #29364 | @carson_anderson |
| salt/modules/win_autoruns.py         | #29788 | @abednarik |
| salt/modules/win_dacl.py             | #29787 | @abednarik |
| salt/modules/win_disk.py             | #29763 | @abednarik |
| salt/modules/win_dns_client.py       | #29762 | @abednarik |
| salt/modules/win_file.py             | #29761 | @abednarik |
| salt/modules/win_firewall.py         | #29760 | @abednarik |
| salt/modules/win_groupadd.py         | #29750 | @abednarik |
| salt/modules/win_ip.py               | #29749 | @abednarik |
| salt/modules/win_iis.py              | #29864 | @abednarik |
| salt/modules/win_network.py          | #29748 | @abednarik |
| salt/modules/win_ntp.py              | #29747 | @abednarik |
| salt/modules/win_path.py             | #29746 | @abednarik |
| salt/modules/win_pkg.py              | #29745 | @abednarik |
| salt/modules/win_powercfg.py         | #29375 | @daveneeley |
| salt/modules/win_repo.py             | #29367 | @daveneeley |
| salt/modules/win_servermanager.py    | | @michaelcoyote |
| salt/modules/win_service.py          | #29739 | @abednarik |
| salt/modules/win_shadow.py           | #29863 | @abednarik |
| salt/modules/win_status.py           | #29399 | @jfindlay |
| salt/modules/win_system.py           | #29615 | @michaelcoyote |
| salt/modules/win_task.py             | #29615 | @michaelcoyote |
| salt/modules/win_timezone.py         | #29615 | @michaelcoyote |
| salt/modules/win_update.py           | #29509 | @michaelcoyote |
| salt/modules/win_useradd.py          | #29509 | @michaelcoyote |
| salt/modules/win_wua.py              | #29509 | @michaelcoyote |
| salt/modules/xapi.py                 | #29508 | @michaelcoyote |
| salt/modules/xmpp.py                 | #29508 | @michaelcoyote |
| salt/modules/yumpkg.py               | #29508 | @michaelcoyote |
| salt/modules/zfs.py                  | #29464 | @michaelcoyote |
| salt/modules/zk_concurrency.py       | #29464 | @michaelcoyote |
| salt/modules/znc.py                  | #29464 | @michaelcoyote |
| salt/modules/zpool.py                | #29464 | @michaelcoyote |
| salt/modules/zypper.py               | #29464 | @michaelcoyote |