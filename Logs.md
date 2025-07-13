stunnel

```
[suuser@TFOA-clab01 ~]$ ssh admin@clab-gobmp-tls-gobgp-stunnel
Warning: Permanently added 'clab-gobmp-tls-gobgp-stunnel,3fff:172:20:20::2' (ECDSA) to the list of known hosts.
admin@clab-gobmp-tls-gobgp-stunnel's password: 
Welcome to Ubuntu 24.04.2 LTS (GNU/Linux 4.18.0-553.6.1.el8.x86_64 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

Last login: Sun Jul 13 08:29:28 2025 from 3fff:172:20:20::1
Could not chdir to home directory /home/ubuntu: Permission denied
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

-bash: /home/ubuntu/.bash_profile: Permission denied
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ stunnel /etc/stunnel/stunnel.conf
2025.07.13 08:29:54 LOG6[ui]: Initializing inetd mode configuration
2025.07.13 08:29:54 LOG6[ui]: Initializing inetd mode configuration
2025.07.13 08:29:54 LOG7[ui]: Clients allowed=500
2025.07.13 08:29:54 LOG7[ui]: Clients allowed=500
2025.07.13 08:29:54 LOG5[ui]: stunnel 5.72 on x86_64-pc-linux-gnu platform
2025.07.13 08:29:54 LOG5[ui]: stunnel 5.72 on x86_64-pc-linux-gnu platform
2025.07.13 08:29:54 LOG5[ui]: Compiled/running with OpenSSL 3.0.13 30 Jan 2024
2025.07.13 08:29:54 LOG5[ui]: Compiled/running with OpenSSL 3.0.13 30 Jan 2024
2025.07.13 08:29:54 LOG5[ui]: Threading:PTHREAD Sockets:POLL,IPv6,SYSTEMD TLS:ENGINE,OCSP,PSK,SNI Auth:LIBWRAP
2025.07.13 08:29:54 LOG5[ui]: Threading:PTHREAD Sockets:POLL,IPv6,SYSTEMD TLS:ENGINE,OCSP,PSK,SNI Auth:LIBWRAP
2025.07.13 08:29:54 LOG7[ui]: errno: (*__errno_location ())
2025.07.13 08:29:54 LOG7[ui]: errno: (*__errno_location ())
2025.07.13 08:29:54 LOG6[ui]: Initializing inetd mode configuration
2025.07.13 08:29:54 LOG6[ui]: Initializing inetd mode configuration
2025.07.13 08:29:54 LOG5[ui]: Reading configuration from file /etc/stunnel/stunnel.conf
2025.07.13 08:29:54 LOG5[ui]: Reading configuration from file /etc/stunnel/stunnel.conf
2025.07.13 08:29:54 LOG5[ui]: UTF-8 byte order mark not detected
2025.07.13 08:29:54 LOG5[ui]: UTF-8 byte order mark not detected
2025.07.13 08:29:54 LOG5[ui]: FIPS mode disabled
2025.07.13 08:29:54 LOG5[ui]: FIPS mode disabled
2025.07.13 08:29:54 LOG6[ui]: Compression disabled
2025.07.13 08:29:54 LOG6[ui]: Compression disabled
2025.07.13 08:29:54 LOG7[ui]: No PRNG seeding was required
2025.07.13 08:29:54 LOG7[ui]: No PRNG seeding was required
2025.07.13 08:29:54 LOG6[ui]: Initializing service [BMPS]
2025.07.13 08:29:54 LOG6[ui]: Initializing service [BMPS]
2025.07.13 08:29:54 LOG7[ui]: Initializing context [BMPS]
2025.07.13 08:29:54 LOG7[ui]: Initializing context [BMPS]
2025.07.13 08:29:54 LOG6[ui]: OpenSSL security level is used: 2
2025.07.13 08:29:54 LOG6[ui]: OpenSSL security level is used: 2
2025.07.13 08:29:54 LOG7[ui]: Ciphers: HIGH:!aNULL:!SSLv2:!DH:!kDHEPSK
2025.07.13 08:29:54 LOG7[ui]: Ciphers: HIGH:!aNULL:!SSLv2:!DH:!kDHEPSK
2025.07.13 08:29:54 LOG7[ui]: TLSv1.3 ciphersuites: TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256
2025.07.13 08:29:54 LOG7[ui]: TLSv1.3 ciphersuites: TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256
2025.07.13 08:29:54 LOG7[ui]: TLS options: 0x1E100000 (+0x1C000000, -0x0)
2025.07.13 08:29:54 LOG7[ui]: TLS options: 0x1E100000 (+0x1C000000, -0x0)
2025.07.13 08:29:54 LOG6[ui]: Session resumption enabled
2025.07.13 08:29:54 LOG6[ui]: Session resumption enabled
2025.07.13 08:29:54 LOG6[ui]: Loading certificate from file: /etc/stunnel/server.crt
2025.07.13 08:29:54 LOG6[ui]: Loading certificate from file: /etc/stunnel/server.crt
2025.07.13 08:29:54 LOG6[ui]: Certificate loaded from file: /etc/stunnel/server.crt
2025.07.13 08:29:54 LOG6[ui]: Certificate loaded from file: /etc/stunnel/server.crt
2025.07.13 08:29:54 LOG6[ui]: Loading private key from file: /etc/stunnel/server.key
2025.07.13 08:29:54 LOG6[ui]: Loading private key from file: /etc/stunnel/server.key
2025.07.13 08:29:54 LOG4[ui]: Insecure file permissions on /etc/stunnel/server.key
2025.07.13 08:29:54 LOG4[ui]: Insecure file permissions on /etc/stunnel/server.key
2025.07.13 08:29:54 LOG6[ui]: Private key loaded from file: /etc/stunnel/server.key
2025.07.13 08:29:54 LOG6[ui]: Private key loaded from file: /etc/stunnel/server.key
2025.07.13 08:29:54 LOG7[ui]: Private key check succeeded
2025.07.13 08:29:54 LOG7[ui]: Private key check succeeded
2025.07.13 08:29:54 LOG6[ui]: Configured trusted server CA: CN=bmps-ca
2025.07.13 08:29:54 LOG6[ui]: Configured trusted server CA: CN=bmps-ca
2025.07.13 08:29:54 LOG4[ui]: Service [BMPS] uses "verifyChain" without subject checks
2025.07.13 08:29:54 LOG4[ui]: Service [BMPS] uses "verifyChain" without subject checks
2025.07.13 08:29:54 LOG4[ui]: Use "checkHost" or "checkIP" to restrict trusted certificates
2025.07.13 08:29:54 LOG4[ui]: Use "checkHost" or "checkIP" to restrict trusted certificates
2025.07.13 08:29:54 LOG7[ui]: OCSP: Client OCSP stapling enabled
2025.07.13 08:29:54 LOG7[ui]: OCSP: Client OCSP stapling enabled
2025.07.13 08:29:54 LOG6[ui]: DH initialization skipped: client section
2025.07.13 08:29:54 LOG6[ui]: DH initialization skipped: client section
2025.07.13 08:29:54 LOG7[ui]: ECDH initialization
2025.07.13 08:29:54 LOG7[ui]: ECDH initialization
2025.07.13 08:29:54 LOG7[ui]: ECDH initialized with curves X25519:P-256:X448:P-521:P-384
2025.07.13 08:29:54 LOG7[ui]: ECDH initialized with curves X25519:P-256:X448:P-521:P-384
2025.07.13 08:29:54 LOG5[ui]: Configuration successful
2025.07.13 08:29:54 LOG5[ui]: Configuration successful
2025.07.13 08:29:54 LOG7[ui]: Deallocating deployed section defaults
2025.07.13 08:29:54 LOG7[ui]: Deallocating deployed section defaults
2025.07.13 08:29:54 LOG7[ui]: Cleaning up context [stunnel]
2025.07.13 08:29:54 LOG7[ui]: Cleaning up context [stunnel]
2025.07.13 08:29:54 LOG7[ui]: Binding service [BMPS]
2025.07.13 08:29:54 LOG7[ui]: Binding service [BMPS]
2025.07.13 08:29:54 LOG7[ui]: Listening file descriptor created (FD=8)
2025.07.13 08:29:54 LOG7[ui]: Listening file descriptor created (FD=8)
2025.07.13 08:29:54 LOG7[ui]: Setting accept socket options (FD=8)
2025.07.13 08:29:54 LOG7[ui]: Setting accept socket options (FD=8)
2025.07.13 08:29:54 LOG7[ui]: Option SO_REUSEADDR set on accept socket
2025.07.13 08:29:54 LOG7[ui]: Option SO_REUSEADDR set on accept socket
2025.07.13 08:29:54 LOG6[ui]: Service [BMPS] (FD=8) bound to 0.0.0.0:5001
2025.07.13 08:29:54 LOG6[ui]: Service [BMPS] (FD=8) bound to 0.0.0.0:5001
2025.07.13 08:29:54 LOG7[ui]: No pid file being created
2025.07.13 08:29:54 LOG7[ui]: No pid file being created
2025.07.13 08:29:54 LOG7[per-second]: Per-second thread initialized
2025.07.13 08:29:54 LOG7[per-second]: Per-second thread initialized
2025.07.13 08:29:54 LOG6[ui]: Accepting new connections
2025.07.13 08:29:54 LOG6[ui]: Accepting new connections
2025.07.13 08:29:54 LOG7[per-day]: Per-day thread initialized
2025.07.13 08:29:54 LOG7[per-day]: Per-day thread initialized
2025.07.13 08:29:54 LOG6[per-day]: Executing per-day jobs
2025.07.13 08:29:54 LOG6[per-day]: Executing per-day jobs
2025.07.13 08:29:54 LOG6[per-day]: Per-day jobs completed in 0 seconds
2025.07.13 08:29:54 LOG6[per-day]: Per-day jobs completed in 0 seconds
2025.07.13 08:29:54 LOG7[per-day]: Waiting 86400 seconds
2025.07.13 08:29:54 LOG7[per-day]: Waiting 86400 seconds
2025.07.13 08:30:06 LOG7[ui]: Found 1 ready file descriptor(s)
2025.07.13 08:30:06 LOG7[ui]: Found 1 ready file descriptor(s)
2025.07.13 08:30:06 LOG7[ui]: FD=4 events=0x2001 revents=0x0
2025.07.13 08:30:06 LOG7[ui]: FD=4 events=0x2001 revents=0x0
2025.07.13 08:30:06 LOG7[ui]: FD=8 events=0x2001 revents=0x1
2025.07.13 08:30:06 LOG7[ui]: FD=8 events=0x2001 revents=0x1
2025.07.13 08:30:06 LOG7[ui]: Service [BMPS] accepted (FD=3) from 127.0.0.1:54798
2025.07.13 08:30:06 LOG7[ui]: Service [BMPS] accepted (FD=3) from 127.0.0.1:54798
2025.07.13 08:30:06 LOG7[0]: Service [BMPS] started
2025.07.13 08:30:06 LOG7[0]: Service [BMPS] started
2025.07.13 08:30:06 LOG7[0]: Setting local socket options (FD=3)
2025.07.13 08:30:06 LOG7[0]: Setting local socket options (FD=3)
2025.07.13 08:30:06 LOG7[0]: Option TCP_NODELAY set on local socket
2025.07.13 08:30:06 LOG7[0]: Option TCP_NODELAY set on local socket
2025.07.13 08:30:06 LOG5[0]: Service [BMPS] accepted connection from 127.0.0.1:54798
2025.07.13 08:30:06 LOG5[0]: Service [BMPS] accepted connection from 127.0.0.1:54798
2025.07.13 08:30:06 LOG6[0]: s_connect: connecting 10.1.1.101:7001
2025.07.13 08:30:06 LOG6[0]: s_connect: connecting 10.1.1.101:7001
2025.07.13 08:30:06 LOG7[0]: s_connect: s_poll_wait 10.1.1.101:7001: waiting 10 seconds
2025.07.13 08:30:06 LOG7[0]: s_connect: s_poll_wait 10.1.1.101:7001: waiting 10 seconds
2025.07.13 08:30:06 LOG7[0]: FD=6 events=0x2001 revents=0x0
2025.07.13 08:30:06 LOG7[0]: FD=6 events=0x2001 revents=0x0
2025.07.13 08:30:06 LOG7[0]: FD=10 events=0x2005 revents=0x0
2025.07.13 08:30:06 LOG7[0]: FD=10 events=0x2005 revents=0x0
2025.07.13 08:30:06 LOG5[0]: s_connect: connected 10.1.1.101:7001
2025.07.13 08:30:06 LOG5[0]: s_connect: connected 10.1.1.101:7001
2025.07.13 08:30:06 LOG5[0]: Service [BMPS] connected remote server from 10.1.1.102:49596
2025.07.13 08:30:06 LOG5[0]: Service [BMPS] connected remote server from 10.1.1.102:49596
2025.07.13 08:30:06 LOG7[0]: Setting remote socket options (FD=10)
2025.07.13 08:30:06 LOG7[0]: Setting remote socket options (FD=10)
2025.07.13 08:30:06 LOG7[0]: Option TCP_NODELAY set on remote socket
2025.07.13 08:30:06 LOG7[0]: Option TCP_NODELAY set on remote socket
2025.07.13 08:30:06 LOG7[0]: Remote descriptor (FD=10) initialized
2025.07.13 08:30:06 LOG7[0]: Remote descriptor (FD=10) initialized
2025.07.13 08:30:06 LOG6[0]: SNI: sending servername: 10.1.1.101
2025.07.13 08:30:06 LOG6[0]: SNI: sending servername: 10.1.1.101
2025.07.13 08:30:06 LOG6[0]: Peer certificate required
2025.07.13 08:30:06 LOG6[0]: Peer certificate required
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): before SSL initialization
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): before SSL initialization
2025.07.13 08:30:06 LOG7[0]: Initializing application specific data for session authenticated
2025.07.13 08:30:06 LOG7[0]: Initializing application specific data for session authenticated
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write client hello
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write client hello
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write client hello
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write client hello
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read server hello
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read server hello
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): TLSv1.3 read encrypted extensions
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): TLSv1.3 read encrypted extensions
2025.07.13 08:30:06 LOG6[0]: Received trusted client CA: CN=bmps-ca
2025.07.13 08:30:06 LOG6[0]: Received trusted client CA: CN=bmps-ca
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read server certificate request
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read server certificate request
2025.07.13 08:30:06 LOG7[0]: Verification started at depth=1: CN=bmps-ca
2025.07.13 08:30:06 LOG7[0]: Verification started at depth=1: CN=bmps-ca
2025.07.13 08:30:06 LOG7[0]: CERT: Pre-verification succeeded
2025.07.13 08:30:06 LOG7[0]: CERT: Pre-verification succeeded
2025.07.13 08:30:06 LOG7[0]: OCSP: Ignoring the root certificate
2025.07.13 08:30:06 LOG7[0]: OCSP: Ignoring the root certificate
2025.07.13 08:30:06 LOG6[0]: Certificate accepted at depth=1: CN=bmps-ca
2025.07.13 08:30:06 LOG6[0]: Certificate accepted at depth=1: CN=bmps-ca
2025.07.13 08:30:06 LOG7[0]: Verification started at depth=0: CN=bmps-server
2025.07.13 08:30:06 LOG7[0]: Verification started at depth=0: CN=bmps-server
2025.07.13 08:30:06 LOG7[0]: CERT: Pre-verification succeeded
2025.07.13 08:30:06 LOG7[0]: CERT: Pre-verification succeeded
2025.07.13 08:30:06 LOG6[0]: CERT: No subject checks configured
2025.07.13 08:30:06 LOG6[0]: CERT: No subject checks configured
2025.07.13 08:30:06 LOG7[0]: OCSP: Waiting for OCSP stapling response
2025.07.13 08:30:06 LOG7[0]: OCSP: Waiting for OCSP stapling response
2025.07.13 08:30:06 LOG5[0]: Certificate accepted at depth=0: CN=bmps-server
2025.07.13 08:30:06 LOG5[0]: Certificate accepted at depth=0: CN=bmps-server
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read server certificate
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read server certificate
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): TLSv1.3 read server certificate verify
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): TLSv1.3 read server certificate verify
2025.07.13 08:30:06 LOG7[0]: OCSP stapling: Client callback called
2025.07.13 08:30:06 LOG7[0]: OCSP stapling: Client callback called
2025.07.13 08:30:06 LOG3[0]: OCSP: No OCSP stapling response received
2025.07.13 08:30:06 LOG3[0]: OCSP: No OCSP stapling response received
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read finished
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read finished
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write change cipher spec
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write change cipher spec
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write client certificate
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write client certificate
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write certificate verify
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write certificate verify
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write finished
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS write finished
2025.07.13 08:30:06 LOG7[0]:      1 client connect(s) requested
2025.07.13 08:30:06 LOG7[0]:      1 client connect(s) requested
2025.07.13 08:30:06 LOG7[0]:      1 client connect(s) succeeded
2025.07.13 08:30:06 LOG7[0]:      1 client connect(s) succeeded
2025.07.13 08:30:06 LOG7[0]:      0 client renegotiation(s) requested
2025.07.13 08:30:06 LOG7[0]:      0 client renegotiation(s) requested
2025.07.13 08:30:06 LOG7[0]:      0 session reuse(s)
2025.07.13 08:30:06 LOG7[0]:      0 session reuse(s)
2025.07.13 08:30:06 LOG6[0]: TLS connected: new session negotiated
2025.07.13 08:30:06 LOG6[0]: TLS connected: new session negotiated
2025.07.13 08:30:06 LOG6[0]: TLSv1.3 ciphersuite: TLS_AES_128_GCM_SHA256 (128-bit encryption)
2025.07.13 08:30:06 LOG6[0]: TLSv1.3 ciphersuite: TLS_AES_128_GCM_SHA256 (128-bit encryption)
2025.07.13 08:30:06 LOG6[0]: Peer temporary key: X25519, 253 bits
2025.07.13 08:30:06 LOG6[0]: Peer temporary key: X25519, 253 bits
2025.07.13 08:30:06 LOG7[0]: Compression: null, expansion: null
2025.07.13 08:30:06 LOG7[0]: Compression: null, expansion: null
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSL negotiation finished successfully
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSL negotiation finished successfully
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSL negotiation finished successfully
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSL negotiation finished successfully
2025.07.13 08:30:06 LOG7[0]: Initializing application specific data for session authenticated
2025.07.13 08:30:06 LOG7[0]: Initializing application specific data for session authenticated
2025.07.13 08:30:06 LOG7[0]: Deallocating application specific data for session connect address
2025.07.13 08:30:06 LOG7[0]: Deallocating application specific data for session connect address
2025.07.13 08:30:06 LOG7[0]: New session callback
2025.07.13 08:30:06 LOG7[0]: New session callback
2025.07.13 08:30:06 LOG7[0]: Peer certificate was cached (993 bytes)
2025.07.13 08:30:06 LOG7[0]: Peer certificate was cached (993 bytes)
2025.07.13 08:30:06 LOG6[0]: Session id: 27020531EBB54D71E9685C575E1D3885E9CA724F434B4B43C7037884F37BC902
2025.07.13 08:30:06 LOG6[0]: Session id: 27020531EBB54D71E9685C575E1D3885E9CA724F434B4B43C7037884F37BC902
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read server session ticket
2025.07.13 08:30:06 LOG7[0]: TLS state (connect): SSLv3/TLS read server session ticket
```

goBGP
```
[suuser@TFOA-clab01 ~]$ ssh admin@clab-gobmp-tls-gobgp-stunnel
Warning: Permanently added 'clab-gobmp-tls-gobgp-stunnel,3fff:172:20:20::2' (ECDSA) to the list of known hosts.
admin@clab-gobmp-tls-gobgp-stunnel's password: 
Welcome to Ubuntu 24.04.2 LTS (GNU/Linux 4.18.0-553.6.1.el8.x86_64 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

Could not chdir to home directory /home/ubuntu: Permission denied
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

-bash: /home/ubuntu/.bash_profile: Permission denied
admin@gobgp-stunnel:/$ gobgpd -f /etc/gobgp/gobgp-bmp-test.conf &
[1] 67
admin@gobgp-stunnel:/$ {"level":"info","msg":"gobgpd started","time":"2025-07-13T08:30:06Z"}
{"Topic":"Config","level":"info","msg":"Finished reading the config file","time":"2025-07-13T08:30:06Z"}
{"Key":"192.0.2.99","Topic":"config","level":"info","msg":"Add Peer","time":"2025-07-13T08:30:06Z"}
{"Key":"192.0.2.99","Topic":"Peer","level":"info","msg":"Add a peer configuration","time":"2025-07-13T08:30:06Z"}

admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ gobgp global rib add 30.30.30.0/24 -a ipv4
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ gobgp global rib add a5ad::c001/128 -a ipv6
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ gobgp global rib add cafe::a5ad/128 -a ipv6
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ gobgp global rib add 31.30.30.0/24 -a ipv4
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ 
admin@gobgp-stunnel:/$ gobgp global rib add 32.30.30.0/24 -a ipv4
admin@gobgp-stunnel:/$ 
```

goBMP
```
[suuser@TFOA-clab01 ~]$ ssh admin@clab-gobmp-tls-gobmp
Warning: Permanently added 'clab-gobmp-tls-gobmp,3fff:172:20:20::3' (ECDSA) to the list of known hosts.
admin@clab-gobmp-tls-gobmp's password: 
Welcome to Ubuntu 24.04.2 LTS (GNU/Linux 4.18.0-553.6.1.el8.x86_64 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

Could not chdir to home directory /home/ubuntu: Permission denied
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

-bash: /home/ubuntu/.bash_profile: Permission denied
admin@gobmp:/$ ./gobmp --dump console \
        --tls-port 7001 \
        --tls-cert client.crt \
        --tls-key client.key \
        --tls-ca ca.crt \
        --v=7
I0713 08:29:20.107556      47 gobmp.go:133] console publisher has been successfully initialized.
I0713 08:29:20.108059      47 gobmpsrv.go:41] Starting gobmp server on [::]:5000 (BMP), intercept mode: false
I0713 08:29:20.108090      47 gobmpsrv.go:41] Starting gobmp server on [::]:7001 (BMPS), intercept mode: false


I0713 08:30:06.213508      47 gobmpsrv.go:60] client 10.1.1.102:49596 accepted, calling bmpWorker
I0713 08:30:06.221011      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x19, 0x04 ]
I0713 08:30:06.221033      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x19, 0x04 ]
I0713 08:30:06.221047      47 initiation.go:19] BMP Initiation Message Raw: [ 0x00, 0x02, 0x00, 0x05, 0x47, 0x6F, 0x42, 0x47, 0x50, 0x00, 0x01, 0x00, 0x06, 0x33, 0x2E, 0x33, 0x37, 0x2E, 0x30 ]
I0713 08:30:48.263655      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x56, 0x00 ]
I0713 08:30:48.263694      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x56, 0x00 ]
I0713 08:30:48.263712      47 per-peer-header.go:177] BMP Per Peer Header Raw: [ 0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFD, 0xE8, 0xC0, 0x00, 0x02, 0x01, 0x68, 0x73, 0x6E, 0xB8, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:30:48.263728      47 route-monitor.go:19] BMP Route Monitor Message Raw: [ 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00, 0x26, 0x02, 0x00, 0x00, 0x00, 0x0B, 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00, 0x18, 0x1E, 0x1E, 0x1E ] length: 38
I0713 08:30:48.263738      47 bgp-update.go:113] BGPUpdate Raw: [ 0x00, 0x00, 0x00, 0x0B, 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00, 0x18, 0x1E, 0x1E, 0x1E ]
I0713 08:30:48.263746      47 bgp-path-attribute.go:21] BGPPathAttributes Raw: [ 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:30:48.263754      47 bgp-base-attributes.go:126] UnmarshalBGPBaseAttributes RAW: [ 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:30:48.263874      47 route.go:30] Routes Raw: [ 0x18, 0x1E, 0x1E, 0x1E ] Path ID flag: false
gobmp: 08:30:48.264060 {MsgType:74 MsgHash: Msg:{"action":"add","base_attrs":{"base_attr_hash":"a708eedb5adc6ccf38597440f12b7be6","origin":"incomplete","nexthop":"0.0.0.0","is_atomic_agg":false},"peer_hash":"6dba67d4f2a93fea17c5e50320cf4230","peer_ip":"0.0.0.0","peer_type":3,"peer_asn":65000,"timestamp":"2025-07-13T08:30:48Z","prefix":"30.30.30.0","prefix_len":24,"is_ipv4":true,"nexthop":"0.0.0.0","is_nexthop_ipv4":true,"is_adj_rib_in_post_policy":false,"is_adj_rib_out_post_policy":false,"is_loc_rib_filtered":false}}
I0713 08:31:16.315375      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x74, 0x00 ]
I0713 08:31:16.315415      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x74, 0x00 ]
I0713 08:31:16.315433      47 per-peer-header.go:177] BMP Per Peer Header Raw: [ 0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFD, 0xE8, 0xC0, 0x00, 0x02, 0x01, 0x68, 0x73, 0x6E, 0xD4, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:31:16.315449      47 route-monitor.go:19] BMP Route Monitor Message Raw: [ 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00, 0x44, 0x02, 0x00, 0x00, 0x00, 0x2D, 0x40, 0x01, 0x01, 0x02, 0x80, 0x0E, 0x26, 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xA5, 0xAD, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xC0, 0x01 ] length: 68
I0713 08:31:16.315462      47 bgp-update.go:113] BGPUpdate Raw: [ 0x00, 0x00, 0x00, 0x2D, 0x40, 0x01, 0x01, 0x02, 0x80, 0x0E, 0x26, 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xA5, 0xAD, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xC0, 0x01 ]
I0713 08:31:16.315473      47 bgp-path-attribute.go:21] BGPPathAttributes Raw: [ 0x40, 0x01, 0x01, 0x02, 0x80, 0x0E, 0x26, 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xA5, 0xAD, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xC0, 0x01 ]
I0713 08:31:16.315483      47 bgp-base-attributes.go:126] UnmarshalBGPBaseAttributes RAW: [ 0x40, 0x01, 0x01, 0x02, 0x80, 0x0E, 0x26, 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xA5, 0xAD, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xC0, 0x01 ]
I0713 08:31:16.315507      47 mp-reach-nlri.go:190] MPReachNLRI Raw: [ 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xA5, 0xAD, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xC0, 0x01 ] SRv6 flag: false add path: map[]
I0713 08:31:16.315537      47 unicast.go:16] MP Unicast NLRI Raw: [ 0x80, 0xA5, 0xAD, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xC0, 0x01 ]
I0713 08:31:16.315545      47 route.go:30] Routes Raw: [ 0x80, 0xA5, 0xAD, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xC0, 0x01 ] Path ID flag: false
gobmp: 08:31:16.315571 {MsgType:76 MsgHash: Msg:{"action":"add","base_attrs":{"base_attr_hash":"874a51d38dd9c774623c180873ad801c","origin":"incomplete","is_atomic_agg":false},"peer_hash":"6dba67d4f2a93fea17c5e50320cf4230","peer_ip":"0.0.0.0","peer_type":3,"peer_asn":65000,"timestamp":"2025-07-13T08:31:16Z","prefix":"a5ad::c001","prefix_len":128,"is_ipv4":false,"nexthop":"::","is_nexthop_ipv4":false,"is_adj_rib_in_post_policy":false,"is_adj_rib_out_post_policy":false,"is_loc_rib_filtered":false}}
I0713 08:31:26.608419      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x74, 0x00 ]
I0713 08:31:26.608461      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x74, 0x00 ]
I0713 08:31:26.608478      47 per-peer-header.go:177] BMP Per Peer Header Raw: [ 0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFD, 0xE8, 0xC0, 0x00, 0x02, 0x01, 0x68, 0x73, 0x6E, 0xDE, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:31:26.608510      47 route-monitor.go:19] BMP Route Monitor Message Raw: [ 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00, 0x44, 0x02, 0x00, 0x00, 0x00, 0x2D, 0x40, 0x01, 0x01, 0x02, 0x80, 0x0E, 0x26, 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xCA, 0xFE, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xA5, 0xAD ] length: 68
I0713 08:31:26.608523      47 bgp-update.go:113] BGPUpdate Raw: [ 0x00, 0x00, 0x00, 0x2D, 0x40, 0x01, 0x01, 0x02, 0x80, 0x0E, 0x26, 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xCA, 0xFE, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xA5, 0xAD ]
I0713 08:31:26.608534      47 bgp-path-attribute.go:21] BGPPathAttributes Raw: [ 0x40, 0x01, 0x01, 0x02, 0x80, 0x0E, 0x26, 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xCA, 0xFE, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xA5, 0xAD ]
I0713 08:31:26.608544      47 bgp-base-attributes.go:126] UnmarshalBGPBaseAttributes RAW: [ 0x40, 0x01, 0x01, 0x02, 0x80, 0x0E, 0x26, 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xCA, 0xFE, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xA5, 0xAD ]
I0713 08:31:26.608570      47 mp-reach-nlri.go:190] MPReachNLRI Raw: [ 0x00, 0x02, 0x01, 0x10, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x80, 0xCA, 0xFE, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xA5, 0xAD ] SRv6 flag: false add path: map[]
I0713 08:31:26.608600      47 unicast.go:16] MP Unicast NLRI Raw: [ 0x80, 0xCA, 0xFE, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xA5, 0xAD ]
I0713 08:31:26.608608      47 route.go:30] Routes Raw: [ 0x80, 0xCA, 0xFE, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xA5, 0xAD ] Path ID flag: false
gobmp: 08:31:26.608635 {MsgType:76 MsgHash: Msg:{"action":"add","base_attrs":{"base_attr_hash":"874a51d38dd9c774623c180873ad801c","origin":"incomplete","is_atomic_agg":false},"peer_hash":"6dba67d4f2a93fea17c5e50320cf4230","peer_ip":"0.0.0.0","peer_type":3,"peer_asn":65000,"timestamp":"2025-07-13T08:31:26Z","prefix":"cafe::a5ad","prefix_len":128,"is_ipv4":false,"nexthop":"::","is_nexthop_ipv4":false,"is_adj_rib_in_post_policy":false,"is_adj_rib_out_post_policy":false,"is_loc_rib_filtered":false}}
I0713 08:31:48.776991      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x56, 0x00 ]
I0713 08:31:48.777032      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x56, 0x00 ]
I0713 08:31:48.777050      47 per-peer-header.go:177] BMP Per Peer Header Raw: [ 0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFD, 0xE8, 0xC0, 0x00, 0x02, 0x01, 0x68, 0x73, 0x6E, 0xF4, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:31:48.777061      47 route-monitor.go:19] BMP Route Monitor Message Raw: [ 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00, 0x26, 0x02, 0x00, 0x00, 0x00, 0x0B, 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00, 0x18, 0x1F, 0x1E, 0x1E ] length: 38
I0713 08:31:48.777071      47 bgp-update.go:113] BGPUpdate Raw: [ 0x00, 0x00, 0x00, 0x0B, 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00, 0x18, 0x1F, 0x1E, 0x1E ]
I0713 08:31:48.777079      47 bgp-path-attribute.go:21] BGPPathAttributes Raw: [ 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:31:48.777101      47 bgp-base-attributes.go:126] UnmarshalBGPBaseAttributes RAW: [ 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:31:48.777132      47 route.go:30] Routes Raw: [ 0x18, 0x1F, 0x1E, 0x1E ] Path ID flag: false
gobmp: 08:31:48.777159 {MsgType:74 MsgHash: Msg:{"action":"add","base_attrs":{"base_attr_hash":"a708eedb5adc6ccf38597440f12b7be6","origin":"incomplete","nexthop":"0.0.0.0","is_atomic_agg":false},"peer_hash":"6dba67d4f2a93fea17c5e50320cf4230","peer_ip":"0.0.0.0","peer_type":3,"peer_asn":65000,"timestamp":"2025-07-13T08:31:48Z","prefix":"31.30.30.0","prefix_len":24,"is_ipv4":true,"nexthop":"0.0.0.0","is_nexthop_ipv4":true,"is_adj_rib_in_post_policy":false,"is_adj_rib_out_post_policy":false,"is_loc_rib_filtered":false}}
I0713 08:31:57.435013      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x56, 0x00 ]
I0713 08:31:57.435055      47 common-header.go:25] BMP CommonHeader Raw: [ 0x03, 0x00, 0x00, 0x00, 0x56, 0x00 ]
I0713 08:31:57.435073      47 per-peer-header.go:177] BMP Per Peer Header Raw: [ 0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFD, 0xE8, 0xC0, 0x00, 0x02, 0x01, 0x68, 0x73, 0x6E, 0xFD, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:31:57.435084      47 route-monitor.go:19] BMP Route Monitor Message Raw: [ 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00, 0x26, 0x02, 0x00, 0x00, 0x00, 0x0B, 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00, 0x18, 0x20, 0x1E, 0x1E ] length: 38
I0713 08:31:57.435094      47 bgp-update.go:113] BGPUpdate Raw: [ 0x00, 0x00, 0x00, 0x0B, 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00, 0x18, 0x20, 0x1E, 0x1E ]
I0713 08:31:57.435102      47 bgp-path-attribute.go:21] BGPPathAttributes Raw: [ 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:31:57.435110      47 bgp-base-attributes.go:126] UnmarshalBGPBaseAttributes RAW: [ 0x40, 0x01, 0x01, 0x02, 0x40, 0x03, 0x04, 0x00, 0x00, 0x00, 0x00 ]
I0713 08:31:57.435140      47 route.go:30] Routes Raw: [ 0x18, 0x20, 0x1E, 0x1E ] Path ID flag: false
gobmp: 08:31:57.435166 {MsgType:74 MsgHash: Msg:{"action":"add","base_attrs":{"base_attr_hash":"a708eedb5adc6ccf38597440f12b7be6","origin":"incomplete","nexthop":"0.0.0.0","is_atomic_agg":false},"peer_hash":"6dba67d4f2a93fea17c5e50320cf4230","peer_ip":"0.0.0.0","peer_type":3,"peer_asn":65000,"timestamp":"2025-07-13T08:31:57Z","prefix":"32.30.30.0","prefix_len":24,"is_ipv4":true,"nexthop":"0.0.0.0","is_nexthop_ipv4":true,"is_adj_rib_in_post_policy":false,"is_adj_rib_out_post_policy":false,"is_loc_rib_filtered":false}}

```

PCAP 

