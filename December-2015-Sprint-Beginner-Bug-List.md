To get assigned to an issue, notify @jfindlay or @Ch3ll in irc://irc.freenode.net/#salt-dev-training and we will update the table accordingly. (Use https://webchat.freenode.net/ if you are not setup with an IRC client.

The beginner items consist of replacing all `return False` statements in the `__virtual__` functions in the files named with `return (False, '<reason>')`, where `<reason>` is the reason the module cannot be loaded.  See [the documentation](https://docs.saltstack.com/en/latest/ref/modules/index.html#returning-error-information-from-virtual) for an example.

| Execution Module                     | Pull Request URL | Assignee(s) |
| ------------------------------------ | ---------------- | ----------- |
| salt/modules/alternatives.py         | https://github.com/saltstack/salt/pull/29351 | @jfindlay |
| salt/modules/apache.py               | https://github.com/saltstack/salt/pull/29352 | @brian_simons |
| salt/modules/aptpkg.py               | https://github.com/saltstack/salt/pull/29362 | @SyedAli |
| salt/modules/archive.py              | | @SyedAli |
| salt/modules/at.py                   | https://github.com/saltstack/salt/pull/29368 | @SyedAli |
| salt/modules/augeas_cfg.py           | https://github.com/saltstack/salt/pull/29355 | @spuder |
| salt/modules/aws_sqs.py              | https://github.com/saltstack/salt/pull/29368 | @syedali |
| salt/modules/bamboohr.py             | https://github.com/saltstack/salt/pull/29432 | @brendan-rius |
| salt/modules/bluez.py                | | |
| salt/modules/boto_asg.py             | | |
| salt/modules/boto_cfn.py             | https://github.com/saltstack/salt/pull/29368 | @syedali |
| salt/modules/boto_cloudwatch.py      | https://github.com/saltstack/salt/pull/28624 | @hyn-salt |
| salt/modules/boto_dynamodb.py        | https://github.com/saltstack/salt/pull/29368 | @syedali |
| salt/modules/boto_ec2.py             | https://github.com/saltstack/salt/pull/29415 | @michaelcoyote |
| salt/modules/boto_elasticache.py     | https://github.com/saltstack/salt/pull/29368 | @sysedali |
| salt/modules/boto_elb.py             | https://github.com/saltstack/salt/pull/29436 | @michaelcoyote |
| salt/modules/boto_iam.py             | | |
| salt/modules/boto_kms.py             | | |
| salt/modules/boto_rds.py             | | |
| salt/modules/boto_route53.py         | | |
| salt/modules/boto_secgroup.py        | | |
| salt/modules/boto_sns.py             | | |
| salt/modules/boto_sqs.py             | | |
| salt/modules/boto_vpc.py             | | |
| salt/modules/brew.py                 | | |
| salt/modules/bridge.py               | | |
| salt/modules/cassandra_cql.py        | | |
| salt/modules/cassandra.py            | | |
| salt/modules/chassis.py              | | |
| salt/modules/chef.py                 | https://github.com/saltstack/salt/pull/29354 | @spuder |
| salt/modules/chocolatey.py           | https://github.com/saltstack/salt/pull/29356 | @spuder |
| salt/modules/cloud.py                | | |
| salt/modules/cpan.py                 | https://github.com/saltstack/salt/pull/29357 | @carsonoid|
| salt/modules/cron.py                 | https://github.com/saltstack/salt/pull/29360 | @indrgun |
| salt/modules/cyg.py                  | | |
| salt/modules/darwin_pkgutil.py       | | |
| salt/modules/ddns.py                 | | |
| salt/modules/deb_apache.py           | | |
| salt/modules/debbuild.py             | | |
| salt/modules/debconfmod.py           | | |
| salt/modules/debian_ip.py            | | |
| salt/modules/debian_service.py       | | |
| salt/modules/deb_postgres.py         | | |
| salt/modules/disk.py                 | https://github.com/saltstack/salt/pull/29361 | @daveneeley |
| salt/modules/dnsmasq.py              | | |
| salt/modules/dockerio.py             | | |
| salt/modules/drac.py                 | | |
| salt/modules/dracr.py                | | |
| salt/modules/ebuild.py               | | |
| salt/modules/eix.py                  | | |
| salt/modules/elasticsearch.py        | https://github.com/saltstack/salt/pull/29358 | @spuder |
| salt/modules/eselect.py              | | |
| salt/modules/extfs.py                | | |
| salt/modules/file.py                 | | |
| salt/modules/firewalld.py            | | |
| salt/modules/freebsdpkg.py           | | |
| salt/modules/freebsdservice.py       | | |
| salt/modules/gentoolkitmod.py        | | |
| salt/modules/gentoo_service.py       | | |
| salt/modules/glance.py               | | |
| salt/modules/gnomedesktop.py         | | |
| salt/modules/gpg.py                  | | |
| salt/modules/groupadd.py             | | |
| salt/modules/grub_legacy.py          | | |
| salt/modules/guestfs.py              | | |
| salt/modules/hadoop.py               | | |
| salt/modules/haproxyconn.py          | | |
| salt/modules/htpasswd.py             | | |
| salt/modules/ilo.py                  | | |
| salt/modules/influx.py               | | |
| salt/modules/ipset.py                | | |
| salt/modules/iptables.py             | | |
| salt/modules/junos.py                | https://github.com/saltstack/salt/pull/29378 | @Darien |
| salt/modules/kerberos.py             | | |
| salt/modules/keyboard.py             | | |
| salt/modules/keystone.py             | | |
| salt/modules/launchctl.py            | | |
| salt/modules/layman.py               | | |
| salt/modules/ldapmod.py              | | |
| salt/modules/linux_acl.py            | | |
| salt/modules/linux_lvm.py            | | |
| salt/modules/linux_sysctl.py         | | |
| salt/modules/locate.py               | | |
| salt/modules/logadm.py               | | |
| salt/modules/logrotate.py            | | |
| salt/modules/lvs.py                  | | |
| salt/modules/lxc.py                  | | |
| salt/modules/mac_group.py            | | |
| salt/modules/macports.py             | | |
| salt/modules/mac_user.py             | | @Darien |
| salt/modules/makeconf.py             | | |
| salt/modules/mdadm.py                | | |
| salt/modules/mod_random.py           | | |
| salt/modules/mongodb.py              | | |
| salt/modules/monit.py                | | |
| salt/modules/moosefs.py              | | |
| salt/modules/mount.py                | | @dn3ff |
| salt/modules/mssql.py                | | |
| salt/modules/munin.py                | | |
| salt/modules/mysql.py                | | |
| salt/modules/nagios.py               | | |
| salt/modules/netbsdservice.py        | | |
| salt/modules/netscaler.py            | | |
| salt/modules/network.py              | | |
| salt/modules/nfs3.py                 | | |
| salt/modules/nftables.py             | | |
| salt/modules/nginx.py                | | |
| salt/modules/nspawn.py               | | |
| salt/modules/omapi.py                | | |
| salt/modules/openbsdpkg.py           | | |
| salt/modules/openbsdrcctl.py         | | |
| salt/modules/openbsdservice.py       | | |
| salt/modules/openstack_config.py     | | |
| salt/modules/osquery.py              | | |
| salt/modules/osxdesktop.py           | | |
| salt/modules/pacman.py               | | |
| salt/modules/pam.py                  | | |
| salt/modules/parted.py               | | |
| salt/modules/pkgin.py                | | |
| salt/modules/pkgng.py                | | |
| salt/modules/pkgutil.py              | | |
| salt/modules/portage_config.py       | | |
| salt/modules/postfix.py              | | |
| salt/modules/postgres.py             | | |
| salt/modules/poudriere.py            | | |
| salt/modules/powerpath.py            | | |
| salt/modules/ps.py                   | | |
| salt/modules/puppet.py               | | |
| salt/modules/pw_user.py              | | |
| salt/modules/qemu_img.py             | | |
| salt/modules/qemu_nbd.py             | | |
| salt/modules/quota.py                | | |
| salt/modules/rallydev.py             | | |
| salt/modules/rbenv.py                | | |
| salt/modules/rdp.py                  | https://github.com/saltstack/salt/pull/29373 | @daveneeley |
| salt/modules/redismod.py             | | |
| salt/modules/reg.py                  | | |
| salt/modules/rest_package.py         | | |
| salt/modules/rest_service.py         | | |
| salt/modules/rh_ip.py                | | |
| salt/modules/rh_service.py           | https://github.com/saltstack/salt/pull/29454 | @jfindlay |
| salt/modules/riak.py                 | | |
| salt/modules/rpmbuild.py             | | |
| salt/modules/rpm.py                  | | |
| salt/modules/saltcloudmod.py         | | |
| salt/modules/selinux.py              | https://github.com/saltstack/salt/pull/29377 | @AsocPro |
| salt/modules/sensors.py              | https://github.com/saltstack/salt/pull/29370 | @AsocPro |
| salt/modules/serverdensity_device.py | https://github.com/saltstack/salt/pull/29374 | @AsocPro |
| salt/modules/service.py              | https://github.com/saltstack/salt/pull/29363 | @AsocPro |
| salt/modules/smartos_imgadm.py       | | |
| salt/modules/smartos_virt.py         | | |
| salt/modules/smartos_vmadm.py        | | |
| salt/modules/smbios.py               | | |
| salt/modules/smf.py                  | | |
| salt/modules/smtp.py                 | https://github.com/saltstack/salt/pull/29366 | @AsocPro |
| salt/modules/solarisips.py           | | |
| salt/modules/solarispkg.py           | | |
| salt/modules/solaris_shadow.py       | | |
| salt/modules/solr.py                 | | |
| salt/modules/splunk_search.py        | | |
| salt/modules/sqlite3.py              | | |
| salt/modules/ssh_package.py          | | |
| salt/modules/ssh.py                  | https://github.com/saltstack/salt/pull/29359 | @slupers|
| salt/modules/ssh_service.py          | | |
| salt/modules/status.py               | | |
| salt/modules/stormpath.py            | | |
| salt/modules/sudo.py                 | | |
| salt/modules/svn.py                  | | |
| salt/modules/sysbench.py             | | |
| salt/modules/sysrc.py                | | |
| salt/modules/systemd.py              | | |
| salt/modules/system_profiler.py      | | |
| salt/modules/system.py               | | |
| salt/modules/test_virtual.py         | | |
| salt/modules/timezone.py             | | |
| salt/modules/tls.py                  | | |
| salt/modules/tomcat.py               | | |
| salt/modules/tuned.py                | | |
| salt/modules/twilio_notify.py        | | |
| salt/modules/upstart.py              | | |
| salt/modules/useradd.py              | | |
| salt/modules/uwsgi.py                | | |
| salt/modules/varnish.py              | | |
| salt/modules/vbox_guest.py           | | |
| salt/modules/virt.py                 | https://github.com/saltstack/salt/pull/29364 | @carson_anderson |
| salt/modules/win_autoruns.py         | | |
| salt/modules/win_dacl.py             | | |
| salt/modules/win_disk.py             | | |
| salt/modules/win_dns_client.py       | | |
| salt/modules/win_file.py             | | |
| salt/modules/win_firewall.py         | | |
| salt/modules/win_groupadd.py         | | |
| salt/modules/win_ip.py               | | |
| salt/modules/win_network.py          | | |
| salt/modules/win_ntp.py              | | |
| salt/modules/win_path.py             | | |
| salt/modules/win_pkg.py              | | |
| salt/modules/win_powercfg.py         | https://github.com/saltstack/salt/pull/29375 | @daveneeley |
| salt/modules/win_repo.py             | https://github.com/saltstack/salt/pull/29367 | @daveneeley |
| salt/modules/win_servermanager.py    | | |
| salt/modules/win_service.py          | | |
| salt/modules/win_shadow.py           | | |
| salt/modules/win_status.py           | https://github.com/saltstack/salt/pull/29399 | @jfindlay |
| salt/modules/win_system.py           | | |
| salt/modules/win_task.py             | | |
| salt/modules/win_timezone.py         | | |
| salt/modules/win_update.py           | | |
| salt/modules/win_useradd.py          | | |
| salt/modules/win_wua.py              | | |
| salt/modules/xapi.py                 | | |
| salt/modules/xmpp.py                 | | |
| salt/modules/yumpkg.py               | | |
| salt/modules/zfs.py                  | | @michaelcoyote |
| salt/modules/zk_concurrency.py       | | @michaelcoyote |
| salt/modules/znc.py                  | | @michaelcoyote |
| salt/modules/zpool.py                | | @michaelcoyote |
| salt/modules/zypper.py               | | @michaelcoyote |