# Endpoint reference

Firmware 1.1.2 Build 20250814. Field names only; no values from the router.

| Endpoint | Operation | Fields |
|---|---|---|
| `admin/firmware?form=upgrade` | read | firmware_version, hardware_version, is_default, model, totaltime, upgraded, upgradetime |
| `admin/status?form=all` | read | access_devices_wired, access_devices_wireless_host, conn_type, cpu1_usage, cpu2_usage, cpu_usage, guest_2g5g_authentication_timeout, guest_2g5g_authentication_type, guest_2g5g_encryption, guest_2g5g_passwd_cycle, guest_2g5g_portal_password, guest_2g5g_psk_cipher, guest_2g5g_psk_key, guest_2g5g_psk_version, guest_2g5g_redirect, guest_2g5g_redirect_url, guest_2g_authentication_timeout, guest_2g_authentication_type, guest_2g_disabled, guest_2g_disabled_by, guest_2g_enable, guest_2g_encryption, guest_2g_extinfo, guest_2g_hidden, guest_2g_portal_password, guest_2g_psk_cipher, guest_2g_psk_key, guest_2g_psk_version, guest_2g_redirect, guest_2g_redirect_url, guest_2g_ssid, guest_5g_authentication_timeout, guest_5g_authentication_type, guest_5g_disabled, guest_5g_disabled_by, guest_5g_enable, guest_5g_encryption, guest_5g_extinfo, guest_5g_hidden, guest_5g_portal_password, +164 more |
| `admin/smart_network?form=game_accelerator` | loadDevice | list of: deviceName, deviceTag, deviceType, downloadLimit, downloadSpeed, enableLimit, enablePriority, host, index, ip, isGuest, key, mac, onlineTime, remainTime, rxrate, signal, speedLimitOnline, timePeriod, trafficUsage, txrate, uploadLimit, uploadSpeed |
| `admin/wireless?form=statistics` | load | list of: encryption, mac, rxpkts, txpkts, type |
| `admin/status?form=internet` | read | internet_status, modem_internet_status, wan_internet_status |
| `admin/network?form=status_ipv4` | read | lan_ipv4_dhcp_enable, lan_ipv4_ipaddr, lan_ipv4_netmask, lan_macaddr, wan_ipv4_conntype, wan_ipv4_gateway, wan_ipv4_ipaddr, wan_ipv4_netmask, wan_ipv4_pridns, wan_ipv4_snddns, wan_ipv4_uptime, wan_macaddr |
| `admin/network?form=status_ipv6` | read | lan_ipv6_assign_type, lan_ipv6_ipaddr, lan_ipv6_link_local_addr, wan_ipv6_conntype, wan_ipv6_enable, wan_ipv6_gateway, wan_ipv6_ip6addr, wan_ipv6_pridns, wan_ipv6_snddns |
| `admin/network?form=wan_ipv6_dynamic` | read | conn_status, conntype, dns_mode, dyn_pridns, dyn_snddns, ip6addr, ip_config, ip_mode, link_status, nonaddress_support, pppshare, prefix, pri_dns, snd_dns, static_pridns, static_snddns |
| `admin/network?form=wan_ipv6_pppoe` | read | access, conn_mode, conn_status, conntype, demand_idle, dns_mode, dnsv6_mode, dyn_ip, dyn_netmask, dyn_pridns, dyn_snddns, inet_ip, inet_pridns, inet_snddns, interval, ip6addr, ip_config, ip_mode, ipv6_config, ipv6_mode, link_status, manual_idle, mtu, nonaddress_support, password, pppshare, server, snd_conn, specific_ip, specific_ipv6, static_ip, static_netmask, static_pridns, static_pridnsv6, static_snddns, static_snddnsv6, time_end, time_start, username |
| `admin/dhcps?form=reservation` | load | list of: comment, enable, hostname, ip, mac |
| `admin/access_control?form=enable` | read | enable, host_mac |
| `admin/access_control?form=mode` | read | access_mode |
| `admin/access_control?form=black_list` | load | list of: .anonymous, .name, .type, deviceType, host, mac, name |
| `admin/iot_security?form=enable` | read | enable |
| `admin/iot_security?form=isolated_list` | load | empty |
| `admin/smart_network?form=patrol_owner_list` | load | empty |
| `admin/status?form=router` | read | list of: duplex, is_wan, name, speed, status |
| `admin/nat?form=vs` | load | list of: enable, external_port, internal_port, ipaddr, name, protocol |
| `admin/dhcps?form=client` | load | list of: ipaddr, leasetime, macaddr, name |
| `admin/openvpn?form=config` | read | access, cert_exist, enabled, interface_type, mask, port, proto, serverip |
| `admin/pptpd?form=config` | read | enabled, netbios_pass, remoteip, samba_access, unencrypted_access |
| `admin/vpnconn?form=config` | list&vpntype=openvpn | empty |
| `admin/vpnconn?form=config` | list&vpntype=pptp | empty |
| `admin/vpn?form=enable` | read | enable, ipsec, type |
| `admin/vpn?form=server` | load | empty |
| `admin/vpn?form=vpn_user_list` | load | empty |
| `admin/easymesh_network?form=get_mesh_device_list_all` | read | empty |
| `admin/wireless?form=wireless_2g` | read | airtime_fairness, channel, current_channel, disabled, disabled_all, disabled_by, enable, enable_portal_multissid, encryption, extinfo, hidden, htmode, hwmode, macaddr, mu_mimo, port, psk_cipher, psk_key, psk_version, server, ssid, txpower, vlanid, wds_status, wep_format1, wep_format2, wep_format3, wep_format4, wep_key1, wep_key2, wep_key3, wep_key4, wep_mode, wep_select, wep_type1, wep_type2, wep_type3, wep_type4, wpa_cipher, wpa_key, +2 more |
| `admin/wireless?form=wireless_5g` | read | airtime_fairness, channel, current_channel, disabled, disabled_all, disabled_by, enable, enable_portal_multissid, encryption, extinfo, hidden, htmode, hwmode, macaddr, mu_mimo, port, psk_cipher, psk_key, psk_version, server, ssid, txpower, vlanid, wds_status, wep_format1, wep_format2, wep_format3, wep_format4, wep_key1, wep_key2, wep_key3, wep_key4, wep_mode, wep_select, wep_type1, wep_type2, wep_type3, wep_type4, wpa_cipher, wpa_key, +2 more |
| `admin/wireless?form=guest_2g` | read | authentication_timeout, authentication_type, disabled, disabled_by, enable, encryption, extinfo, hidden, portal_password, psk_cipher, psk_key, psk_version, redirect, redirect_url, ssid |
| `admin/wireless?form=guest_5g` | read | authentication_timeout, authentication_type, disabled, disabled_by, enable, encryption, extinfo, hidden, portal_password, psk_cipher, psk_key, psk_version, redirect, redirect_url, ssid |
| `admin/network?form=wan_ipv6_status` | read | conntype, enable |
| `admin/network?form=wan_ipv6_protos` | read | list of: name, value |
| `admin/network?form=lan_ipv6` | read | address, assign_type, dhcp_prefix, ndp_prefix, rdnss_prefix, release_time, slaac_prefix |
| `admin/network?form=wan_ipv4_status` | read | autodetect, conntype |
| `admin/network?form=wan_ipv4_protos` | read | list of: name, value |
| `admin/network?form=wan_port_status` | read | wan_port_status |
| `admin/network?form=port_speed_current` | read | speed |
| `admin/network?form=lan_fc` | read | rx_enable, tx_enable |
| `admin/network?form=wan_fc` | read | rx_enable, tx_enable |
| `admin/network?form=lan_agg` | read | enable_agg, hashmode, lacpmode, port_settings |
| `admin/network?form=wan_dohdot` | read | not available: invalid dns privacy! |
| `admin/network?form=routes_static` | load | empty |
| `admin/network?form=routes_system` | load | list of: dest, gateway, interface, mask |
| `admin/nat?form=setting` | read | boost_enable, boost_qos_compatible, boost_support, boost_traffic_compatible, enable, reboot_time |
| `admin/nat?form=alg` | read | ftp, h323, ipsec, l2tp, pptp, rtsp, sip, tftp |
| `admin/nat?form=dmz` | read | enable, ipaddr |
| `admin/nat?form=pt` | load | empty |
| `admin/nat?form=fr6` | load | empty |
| `admin/upnp?form=enable` | read | enable |
| `admin/upnp?form=service` | load | empty |
| `admin/ledgeneral?form=setting` | read | enable, ledst_support, time_set |
| `admin/ledpm?form=setting` | read | enable, ledpm_support, time_end, time_start |
| `admin/eco_mode?form=settings` | read | power_mode, time_end, time_start |
| `admin/smart_network?form=qos` | read | down_band, down_unit, enable, enable_app, enable_phy, high, low, max_down_band, max_up_band, max_wan_speed, middle, qos_iptv_compatible, time, up_band, up_unit |
| `admin/smart_network?form=device_priority` | read | not available: no such callback |
| `admin/security_settings?form=new_enable` | read | enable, lan_ping, wan_ping |
| `admin/wireless?form=ofdma` | read | enable |
| `admin/wireless?form=ofdma_mimo` | read | not available: no such callback |
| `admin/wireless?form=twt` | read | enable |
| `admin/wireless?form=smart_connect` | read | smart_enable |
| `admin/wireless?form=region` | read | capability, country, region_list, region_select_permission, support_please_select, support_smart_connect, support_wireless_schedule |
| `admin/wireless?form=wireless_addition_setting` | read | airtime_fairness, beacon_int, bssid, channel, disabled, dtim_period, enable, encryption, extinfo, frag, isolate, psk_key, rts, shortgi, ssid, usb_interference_reduction, wds_mode, wep_format1, wep_format2, wep_format3, wep_format4, wep_key1, wep_key2, wep_key3, wep_key4, wep_mode, wep_select, wep_type1, wep_type2, wep_type3, wep_type4, wmm, wpa_group_rekey, zerowait_dfs |
| `admin/wireless_schedule_v2?form=settings` | read | enable, list, max_rules |
| `admin/imb?form=setting` | read | enable |
| `admin/imb?form=bind_list` | load | empty |
| `admin/imb?form=arp_list` | load | list of: enable, ipaddr, mac, name |
| `admin/iptv?form=setting` | read | cfg_changed, configure, enable, igmp_enable, igmp_snooping_enable, igmp_version, internet_item, internet_tag, internet_vid, internet_vprio, ipphone_enable, ipphone_item, ipphone_tag, ipphone_vid, ipphone_vprio, iptv_allow_lan_configure, iptv_allow_lan_no_internet, iptv_enable, iptv_item, iptv_tag, iptv_vid, iptv_vprio, mciptv_enable, mciptv_item, mciptv_vid, mciptv_vprio, mcwifi_enable, mode, port_settings, qos_iptv_compatible, seltype, support_mode_list, wait_time |
| `admin/iptv?form=udp_proxy_setting` | read | udp_proxy, udp_proxy_enable |
| `admin/time?form=settings` | read | date, day, hour24_enable, hour24_support, ntp_svr1, ntp_svr2, quicksetup, time, time_format, timezone, type |
| `admin/time?form=dst` | read | date, dst_enable, dst_status, end_day, end_hour, end_month, end_week, start_day, start_hour, start_month, start_week, time |
| `admin/reboot?form=set` | read | cycle, enable, time |
| `admin/system?form=sysmode` | read | mode, support |
| `admin/administration?form=remote` | read | enable, http_port, https_port, managers, remote, web_address |
| `admin/administration?form=local` | read | not available: no such callback |
| `admin/administration?form=https` | read | https_enable |
| `admin/firmware?form=auto_upgrade` | read | delay, enable, time |
| `admin/ddns?form=provider` | read | provider |
| `admin/wireguard?form=config` | read | access, address, dns, enable, listen_port, persistent_keepalive, private_key, public_key |
| `admin/l2tpoveripsec?form=config` | read | access, enabled, encrypt, maxconn, netbios_pass, netmask, remoteip, samba_access, subnet |
| `admin/status?form=menu_status` | read | patrol_mark |
| `admin/status?form=wan_speed` | read | down_speed, test_time, up_speed |
