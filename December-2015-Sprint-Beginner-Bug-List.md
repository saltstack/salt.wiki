Edit this page to assign yourself to an issue and then again to add the pull request number, or notify @jfindlay or @Ch3ll in irc://irc.freenode.net/#salt-dev-training. (Use https://webchat.freenode.net/ if you are not setup with an IRC client.

The beginner items consist of replacing all `return False` statements in the `__virtual__` functions in the files named with `return (False, '<reason>')`, where `<reason>` is the reason the module cannot be loaded.  See [the documentation](https://docs.saltstack.com/en/latest/ref/modules/index.html#returning-error-information-from-virtual) for an example.

| Execution Module                     | Pull Request URL | Assignee(s) |
| ------------------------------------ | ---------------- | ----------- |
| salt/modules/alternatives.py         | Done | @jfindlay |
| salt/modules/apache.py               | Done | @SyedAli |
| salt/modules/aptpkg.py               | Done | @SyedAli |
| salt/modules/archive.py              | Done   | @SyedAli |
| salt/modules/at.py                   | Done | @SyedAli |
| salt/modules/augeas_cfg.py           | Done | @spuder |
| salt/modules/aws_sqs.py              | Done | @SyedAli |
| salt/modules/bamboohr.py             | Done | @brendan-rius |
| salt/modules/bigip.py                | Done | @abednarik |
| salt/modules/bluez_bluetooth.py      | Done | @abednarik |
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
| salt/modules/drac.py                 | Done | @tbaker57 |
| salt/modules/dsc.py                  | #29956 | @abednarik |
| salt/modules/dracr.py                | Done | @tbaker57 |
| salt/modules/ebuild.py               | Done | @tbaker57 |
| salt/modules/eix.py                  | Done | @tbaker57 |
| salt/modules/elasticsearch.py        | Done | @spuder |
| salt/modules/eselect.py              | Done | @timhbaker |
| salt/modules/esxi.py                 | Done | @abednarik |
| salt/modules/etcd_mod.py             | Done | @abednarik |
| salt/modules/extfs.py                | Done | @palehose |
| salt/modules/file.py                 | Done | @palehose |
| salt/modules/firewalld.py            | Done | @tbaker57 |
| salt/modules/freebsdpkg.py           | Done | @tbaker57 |
| salt/modules/freebsdkmod.py          | Done | @abednarik |
| salt/modules/freebsdjail.py          | Done | @abednarik |
| salt/modules/freebsdports.py         | Done | @abednarik |
| salt/modules/freebsd_sysctl.py       | Done | @abednarik |
| salt/modules/gentoolkitmod.py        | Done | @tbaker57 |
| salt/modules/gentoo_service.py       | Done | @abednarik |
| salt/modules/github.py               | Done | @abednarik |
| salt/modules/glance.py               | Done | @tbaker57 |
| salt/modules/gnomedesktop.py         | Done | @tbaker57 |
| salt/modules/gpg.py                  | Done | @jfindlay, @palehose |
| salt/modules/groupadd.py             | Done | @tbaker57 |
| salt/modules/grub_legacy.py          | Done | @tbaker57 |
| salt/modules/guestfs.py              | Done | @tbaker57 |
| salt/modules/hadoop.py               | Done | @RocheD |
| salt/modules/haproxyconn.py          | Done | @tbaker57 |
| salt/modules/htpasswd.py             | Deprecated? | |
| salt/modules/ilo.py                  | Done | @tbaker57 |
| salt/modules/influxdb08mod.py        | Done | @tbaker57 |
| salt/modules/influxdbmod.py          | Done | Wolodja, Wentland |
| salt/modules/infoblox.py             | In Progress| @pullit |
| salt/modules/ipset.py                | Done | @tbaker57 |
| salt/modules/iptables.py             | Done | @tbaker57 |
| salt/modules/iwtools.py              | Done | Hall, Joseph |
| salt/modules/jenkinsmod.py           | Done | @terminalmage & @abednarik |
| salt/modules/junos.py                | Done | @rsmekala |
| salt/modules/kerberos.py             | Done | @tbaker57 |
| salt/modules/keyboard.py             | Done | @tbaker57 |
| salt/modules/keystone.py             | Done | @tbaker57 |
| salt/modules/launchctl_service.py    | Done | @twangboy |
| salt/modules/layman.py               | Done | @tbaker57 |
| salt/modules/ldapmod.py              | Done | @abednarik |
| salt/modules/linux_acl.py            | Done | @tbaker57 |
| salt/modules/linux_ip.py             | Done | @abednarik |
| salt/modules/linux_lvm.py            | Done | @tbaker57 |
| salt/modules/linux_sysctl.py         | Done | @tbaker57 |
| salt/modules/locate.py               | Done | @terminalmage |
| salt/modules/logadm.py               | Done | @tbaker57 |
| salt/modules/logrotate.py            | Done | @terminalmage |
| salt/modules/lvs.py                  | Done | @tbaker57 |
| salt/modules/lxc.py                  | Done | @abednarik |
| salt/modules/mac_group.py            | Done | @tbaker57 |
| salt/modules/macports.py             | Deprecated? | |
| salt/modules/mac_user.py             | In Progress | @pullit |
| salt/modules/makeconf.py             | Done | @tbaker57 |
| salt/modules/mdadm_raid.py           | Done | @tbaker57 |
| salt/modules/marathon.py             | Done | @terminalmage |
| salt/modules/memcached.py            | Done | @abednarik |
| salt/modules/mod_random.py           | Done | Algarvio, Pedro |
| salt/modules/mongodb.py              | Done | @tbaker57 |
| salt/modules/monit.py                | Done | @tbaker57 |
| salt/modules/moosefs.py              | Done | @tbaker57 |
| salt/modules/mount.py                | Done | @dn3ff |
| salt/modules/mssql.py                | Done | @tbaker57 |
| salt/modules/munin.py                | Done | @tbaker57 |
| salt/modules/mysql.py                | In Progress | @pullit |
| salt/modules/nagios.py               | Done | @tbaker57 |
| salt/modules/netaddress.py           | Done | @abednarik |
| salt/modules/netbsdservice.py        | Done | @tbaker57 |
| salt/modules/netbsd_sysctl.py        | Done | @abednarik |
| salt/modules/netscaler.py            | Done | @terminalmage |
| salt/modules/network.py              | Done | @tbaker57 |
| salt/modules/nfs3.py                 | Done | @tbaker57 |
| salt/modules/nftables.py             | Done | @tbaker57 |
| salt/modules/nginx.py                | Done | @tbaker57 |
| salt/modules/nova.py                 | Done | @slivik |
| salt/modules/nspawn.py               | Done | @abednarik |
| salt/modules/omapi.py                | Done | @abednarik |
| salt/modules/openbsdpkg.py           | Done | @abednarik |
| salt/modules/openbsdrcctl_service.py | Done | @abednarik |
| salt/modules/openbsdservice.py       | Done | @abednarik |
| salt/modules/openstack_config.py     | In Progress | @pullit |
| salt/modules/openbsd_sysctl.py       | Done | @do3meli |
| salt/modules/opkg.py                 | Done | Austin, Alex |
| salt/modules/oracle.py               | Done | @abednarik |
| salt/modules/osquery.py              | Done | @twangboy |
| salt/modules/osxdesktop.py           | Deprecated? | |
| salt/modules/pacmanpkg.py            | Done | @abednarik |
| salt/modules/pam.py                  | In Progress | @pullit |
| salt/modules/parted_partition.py     | Done | @abednarik & Kruk, Piotr |
| salt/modules/pecl.py                 | Done | @abednarik |
| salt/modules/pkgin.py                | Done | Schrauen, Jorge |
| salt/modules/pkgng.py                | Done | @abednarik |
| salt/modules/pkgutil.py              | Done | @abednarik |
| salt/modules/portage_config.py       | Done | @abednarik |
| salt/modules/postfix.py              | Done | @tbaker57 |
| salt/modules/postgres.py             | Done | Hosmer, Ben |
| salt/modules/poudriere.py            | Done | @tbaker57 |
| salt/modules/powerpath.py            | Done | @thatch45 |
| salt/modules/ps.py                   | Done | @rallytime |
| salt/modules/puppet.py               | Done | @rominf |
| salt/modules/pw_user.py              | Done | @tbaker57 |
| salt/modules/pw_group.py             | Done | @abednarik |
| salt/modules/qemu_img.py             | Done | @tbaker57 |
| salt/modules/qemu_nbd.py             | Done | @tbaker57 |
| salt/modules/quota.py                | Done | @terminalmage |
| salt/modules/rallydev.py             | Done | @tbaker57 |
| salt/modules/rbenv.py                | Done | @tbaker57 |
| salt/modules/rdp.py                  | Done | @daveneeley |
| salt/modules/redismod.py             | Done | @tbaker57 |
| salt/modules/reg.py                  | Done | @twangboy |
| salt/modules/rest_pkg.py             | Done | @terminalmage |
| salt/modules/rest_service.py         | Done | @terminalmage |
| salt/modules/rh_ip.py                | Done | @tbaker57 |
| salt/modules/rh_service.py           | Done | @xopher-mc |
| salt/modules/riak.py                 | Done | @tbaker57 |
| salt/modules/rpmbuild_pkgbuild.py    | Done | Murphy, David |
| salt/modules/rpm_lowpkg.py           | Done | @tbaker57 |
| salt/modules/saltcloudmod.py         | Done | @tbaker57 |
| salt/modules/selinux.py              | Done | @AsocPro |
| salt/modules/sensors.py              | Done | @AsocPro |
| salt/modules/serverdensity_device.py | Done | @AsocPro |
| salt/modules/service.py              | Done | @AsocPro |
| salt/modules/smartos_imgadm.py       | Done | @sjorge |
| salt/modules/smartos_virt.py         | Done | @tbaker57 |
| salt/modules/smartos_vmadm.py        | Done | @sjorge |
| salt/modules/smbios.py               | Done | @isbm |
| salt/modules/smf_service.py          | Done | @tbaker57 |
| salt/modules/smtp.py                 | Done | @AsocPro |
| salt/modules/softwareupdate.py       | Deprecated? | @abednarik |
| salt/modules/solarisipspkg.py        | Done | @terminalmage |
| salt/modules/solarispkg.py           | Done | @abeednarik |
| salt/modules/solaris_shadow.py       | Done | @tbaker57 |
| salt/modules/solaris_user.py         | Done | @abednarik |
| salt/modules/solr.py                 | Done | @tbaker57 |
| salt/modules/splunk.py               | Done | @abednarik |
| salt/modules/splunk_search.py        | Done | @tbaker57 |
| salt/modules/sqlite3.py              | Done | @tbaker57 |
| salt/modules/ssh_pkg.py              | Done | @terminalmage |
| salt/modules/ssh.py                  | Done | @twangboy|
| salt/modules/ssh_service.py          | Done | @terminalmage |
| salt/modules/status.py               | Done | @twangboy |
| salt/modules/stormpath.py            | Deprecated? | |
| salt/modules/sudo.py                 | Deprecated? | |
| salt/modules/svn.py                  | Done | @rominf |
| salt/modules/sysbench.py             | Done | @tbaker57 |
| salt/modules/sysrc.py                | Done | @tbaker57 |
| salt/modules/systemd_service.py      | Done | @terminalmage |
| salt/modules/system_profiler.py      | Done | @abednarik |
| salt/modules/system.py               | Done | @twangboy |
| salt/modules/test_virtual.py         | Done | @abednarik |
| salt/modules/timezone.py             | Done | @twangboy |
| salt/modules/tls.py                  | Done | @jfindlay |
| salt/modules/tomcat.py               | Done | @thor |
| salt/modules/trafficserver.py        | Done | @abednarik |
| salt/modules/tuned.py                | Done | @tbaker57 |
| salt/modules/twilio_notify.py        | Done | @tbaker57 |
| salt/modules/upstart_service.py      | Done | @tbaker57 |
| salt/modules/useradd.py              | Done | Murphy, David |
| salt/modules/uwsgi.py                | Done | @tbaker57 |
| salt/modules/varnish.py              | Done | @tbaker57 |
| salt/modules/vbox_guest.py           | Done | @tbaker57 |
| salt/modules/virt.py                 | Done | @carson_anderson |
| salt/modules/win_autoruns.py         | Done | @abednarik |
| salt/modules/win_dacl.py             | done | @abednarik |
| salt/modules/win_disk.py             | Done | @abednarik |
| salt/modules/win_dns_client.py       | Done | @abednarik |
| salt/modules/win_file.py             | Done | @twangboy |
| salt/modules/win_firewall.py         | Done | @twangboy |
| salt/modules/win_groupadd.py         | Done | @abednarik |
| salt/modules/win_ip.py               | Done | @abednarik |
| salt/modules/win_iis.py              | Done | @abednarik & @twangboy |
| salt/modules/win_network.py          | Done | @twangboy |
| salt/modules/win_ntp.py              | Done | @abednarik |
| salt/modules/win_path.py             | Done | @abednarik |
| salt/modules/win_pkg.py              | Done | @abednarik |
| salt/modules/win_powercfg.py         | Done | @twangboy |
| salt/modules/win_repo.py             | Deprecated? | @daveneeley |
| salt/modules/win_servermanager.py    | Done | Tomas, Nicole |
| salt/modules/win_service.py          | Done | @twangboy |
| salt/modules/win_shadow.py           | Done | @abednarik |
| salt/modules/win_status.py           | Done | @twangboy |
| salt/modules/win_system.py           | Done | @twangboy |
| salt/modules/win_task.py             | Done | @michaelcoyote |
| salt/modules/win_timezone.py         | Done | @twangboy |
| salt/modules/win_update.py           | Deprecated? | @michaelcoyote |
| salt/modules/win_useradd.py          | Done | @twangboy |
| salt/modules/win_wua.py              | Done | @twangboy |
| salt/modules/xapi_virt.py            | Done | @michaelcoyote |
| salt/modules/xmpp.py                 | Done | @michaelcoyote |
| salt/modules/yumpkg.py               | Done | Myers, Colton |
| salt/modules/zfs.py                  | Done | Murphy, David |
| salt/modules/zk_concurrency.py       | Done | @michaelcoyote |
| salt/modules/znc.py                  | Done | @michaelcoyote |
| salt/modules/zpool.py                | Done | Maryniuk, Bo |
| salt/modules/zypperpkg.py            | Done | @michaelcoyote |