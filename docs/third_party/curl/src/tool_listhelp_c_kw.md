# Keywords Index: tool_listhelp.c

**Source:** `third_party/curl/src/tool_listhelp.c`
**Total Keywords:** 500

---


## A

### `ALPN`

```
  {"    --no-alpn",
   "Disable the ALPN TLS extension",
   CURLHELP_TLS | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `API`

```
  {"    --delegation <LEVEL>",
   "GSS-API delegation permission",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ASCII`

```
  {"    --data-ascii <data>",
   "HTTP POST ASCII data",
   CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `AWS`

```
  {"    --aws-sigv4 <provider1[:prvdr2[:reg[:srv]]]>",
   "AWS V4 signature auth",
   CURLHELP_AUTH | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Acceptable`

```
  {"    --hostpubmd5 <md5>",
   "Acceptable MD5 hash of host public key",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_SSH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Account`

```
  {"    --ftp-account <data>",
   "Account data string",
   CURLHELP_FTP | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Add`

```
  {"    --trace-time",
   "Add time stamps to trace/verbose output",
   CURLHELP_VERBOSE | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Agent`

```
  {"-A, --user-agent <name>",
   "Send User-Agent <name> to server",
   CURLHELP_IMPORTANT | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Allow`

```
  {"    --doh-insecure",
   "Allow insecure DoH server connections",
   CURLHELP_DNS | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Append`

```
  {"-a, --append",
   "Append to target file when uploading",
   CURLHELP_FTP | CURLHELP_SFTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Authentication`

```
  {"    --basic",
   "HTTP Basic Authentication",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Auto`

```
  {"    --proxy-ssl-auto-client-cert",
   "Auto client certificate for proxy",
   CURLHELP_PROXY | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `abort`

```
  {"-y, --speed-time <seconds>",
   "Trigger 'speed-limit' abort after this time",
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `abstract`

```
const struct helptxt helptext[] = {
  {"    --abstract-unix-socket <path>",
   "Connect via abstract Unix domain socket",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `account`

```
   CURLHELP_IMAP},
  {"    --ftp-account <data>",
   "Account data string",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `active`

```
   CURLHELP_FTP | CURLHELP_TLS},
  {"    --ftp-ssl-ccc-mode <active/passive>",
   "Set CCC mode",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `addr`

```
   CURLHELP_DNS},
  {"    --dns-ipv4-addr <address>",
   "IPv4 address to use for DNS requests",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `address`

```
   CURLHELP_DNS},
  {"    --dns-ipv4-addr <address>",
   "IPv4 address to use for DNS requests",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `addresses`

```
   CURLHELP_DNS},
  {"    --dns-servers <addresses>",
   "DNS server addrs to use",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `addrs`

```
  {"    --dns-servers <addresses>",
   "DNS server addrs to use",
   CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `after`

```
  {"-c, --cookie-jar <filename>",
   "Save cookies to <filename> after operation",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `against`

```
  {"    --cacert <file>",
   "CA certificate to verify peer against",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `agent`

```
   CURLHELP_IMPORTANT | CURLHELP_AUTH},
  {"-A, --user-agent <name>",
   "Send User-Agent <name> to server",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `algorithms`

```
  {"    --curves <list>",
   "(EC) TLS key exchange algorithms to request",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `all`

```
/*
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `allow`

```
  {"    --connect-timeout <seconds>",
   "Maximum time allowed to connect",
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `allowed`

```
  {"    --connect-timeout <seconds>",
   "Maximum time allowed to connect",
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `allowfails`

```
   CURLHELP_SMTP},
  {"    --mail-rcpt-allowfails",
   "Allow RCPT TO command to fail",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `alpn`

```
   CURLHELP_CURL},
  {"    --no-alpn",
   "Disable the ALPN TLS extension",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `already`

```
  {"    --no-clobber",
   "Do not overwrite files that already exist",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `alt`

```
   CURLHELP_CONNECTION},
  {"    --alt-svc <filename>",
   "Enable alt-svc with this cache file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `alternative`

```
   CURLHELP_FTP | CURLHELP_AUTH},
  {"    --ftp-alternative-to-user <command>",
   "String to replace USER [name]",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `any`

```
   CURLHELP_HTTP},
  {"    --anyauth",
   "Pick any authentication method",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `anyauth`

```
   CURLHELP_HTTP},
  {"    --anyauth",
   "Pick any authentication method",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `append`

```
   CURLHELP_HTTP | CURLHELP_PROXY | CURLHELP_AUTH},
  {"-a, --append",
   "Append to target file when uploading",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ascii`

```
   CURLHELP_IMPORTANT | CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
  {"    --data-ascii <data>",
   "HTTP POST ASCII data",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `attributes`

```
  {"    --xattr",
   "Store metadata in extended file attributes",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `auth`

```
   CURLHELP_HTTP},
  {"    --anyauth",
   "Pick any authentication method",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `authenticating`

```
  {"    --ftp-ssl-ccc",
   "Send CCC after authenticating",
   CURLHELP_FTP | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `authentication`

```
  {"    --anyauth",
   "Pick any authentication method",
   CURLHELP_HTTP | CURLHELP_PROXY | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `authzid`

```
   CURLHELP_CURL | CURLHELP_TIMEOUT},
  {"    --sasl-authzid <identity>",
   "Identity for SASL PLAIN authentication",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `auto`

```
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
 * build:
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `autotools`

```
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
 * build:
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `aws`

```
   CURLHELP_FTP | CURLHELP_SFTP},
  {"    --aws-sigv4 <provider1[:prvdr2[:reg[:srv]]]>",
   "AWS V4 signature auth",
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## B

### `BLKSIZE`

```
  {"    --tftp-blksize <value>",
   "Set TFTP BLKSIZE option",
   CURLHELP_TFTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Basic`

```
  {"    --basic",
   "HTTP Basic Authentication",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Bearer`

```
  {"    --oauth2-bearer <token>",
   "OAuth 2 Bearer Token",
   CURLHELP_AUTH | CURLHELP_IMAP | CURLHELP_POP3 | CURLHELP_SMTP |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `backslash`

```
  {"    --form-escape",
   "Escape form fields using backslash",
   CURLHELP_HTTP | CURLHELP_UPLOAD | CURLHELP_POST},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `bar`

```
   CURLHELP_PROXY},
  {"-#, --progress-bar",
   "Display transfer progress as a bar",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `based`

```
  {"-z, --time-cond <time>",
   "Transfer based on a time condition",
   CURLHELP_HTTP | CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `basic`

```
   CURLHELP_AUTH | CURLHELP_HTTP},
  {"    --basic",
   "HTTP Basic Authentication",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `bearer`

```
   CURLHELP_DEPRECATED},
  {"    --oauth2-bearer <token>",
   "OAuth 2 Bearer Token",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `beast`

```
   CURLHELP_PROXY | CURLHELP_TLS},
  {"    --proxy-ssl-allow-beast",
   "Allow this security flaw for HTTPS proxy",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `before`

```
  {"    --ftp-pret",
   "Send PRET before PASV",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `best`

```
   CURLHELP_LDAP},
  {"    --ssl-revoke-best-effort",
   "Ignore missing cert CRL dist points",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `between`

```
  {"    --retry-delay <seconds>",
   "Wait time between retries",
   CURLHELP_CURL | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `binary`

```
   CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
  {"    --data-binary <data>",
   "HTTP POST binary data",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `blksize`

```
   CURLHELP_TELNET},
  {"    --tftp-blksize <value>",
   "Set TFTP BLKSIZE option",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `body`

```
   CURLHELP_CURL | CURLHELP_GLOBAL},
  {"    --fail-with-body",
   "Fail on HTTP errors but save the body",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `buffer`

```
   CURLHELP_TLS | CURLHELP_HTTP},
  {"-N, --no-buffer",
   "Disable buffering of the output stream",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `buffering`

```
  {"-N, --no-buffer",
   "Disable buffering of the output stream",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `build`

```
 * This source file is generated with the following command in an autotools
 * build:
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `bytes`

```
   CURLHELP_CURL},
  {"    --max-filesize <bytes>",
   "Maximum file size to download",
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## C

### `CCC`

```
  {"    --ftp-ssl-ccc",
   "Send CCC after authenticating",
   CURLHELP_FTP | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CONNECT`

```
   "Connect via abstract Unix domain socket",
   CURLHELP_CONNECTION},
  {"    --alt-svc <filename>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CRL`

```
  {"    --crlf",
   "Convert LF to CRLF in upload",
   CURLHELP_FTP | CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CRLF`

```
  {"    --crlf",
   "Convert LF to CRLF in upload",
   CURLHELP_FTP | CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_AUTH`

```
   "Pick any authentication method",
   CURLHELP_HTTP | CURLHELP_PROXY | CURLHELP_AUTH},
  {"-a, --append",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_CONNECTION`

```
   "Connect via abstract Unix domain socket",
   CURLHELP_CONNECTION},
  {"    --alt-svc <filename>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_CURL`

```
   "Read config from a file",
   CURLHELP_CURL},
  {"    --connect-timeout <seconds>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_DEPRECATED`

```
   "EGD socket path for random data",
   CURLHELP_DEPRECATED},
  {"    --engine <name>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_DNS`

```
   "Connect to host2 instead of host1",
   CURLHELP_CONNECTION | CURLHELP_DNS},
  {"-C, --continue-at <offset>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_FILE`

```
   "File mode for created files",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_FILE | CURLHELP_UPLOAD},
  {"    --crlf",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_FTP`

```
   "Append to target file when uploading",
   CURLHELP_FTP | CURLHELP_SFTP},
  {"    --aws-sigv4 <provider1[:prvdr2[:reg[:srv]]]>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_GLOBAL`

```
   "Fail on first transfer error",
   CURLHELP_CURL | CURLHELP_GLOBAL},
  {"    --fail-with-body",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_HTTP`

```
   "Enable alt-svc with this cache file",
   CURLHELP_HTTP},
  {"    --anyauth",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_IMAP`

```
   "Specify multipart MIME data",
   CURLHELP_HTTP | CURLHELP_UPLOAD | CURLHELP_POST | CURLHELP_IMAP |
   CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_IMPORTANT`

```
   "HTTP POST data",
   CURLHELP_IMPORTANT | CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
  {"    --data-ascii <data>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_LDAP`

```
   CURLHELP_IMAP | CURLHELP_POP3 | CURLHELP_SMTP | CURLHELP_AUTH |
   CURLHELP_LDAP},
  {"    --mail-auth <address>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_OUTPUT`

```
   "Create necessary local directory hierarchy",
   CURLHELP_OUTPUT},
  {"    --create-file-mode <mode>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_POP3`

```
   "List only mode",
   CURLHELP_FTP | CURLHELP_POP3 | CURLHELP_SFTP | CURLHELP_FILE},
  {"    --local-port <range>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_POST`

```
   "HTTP POST data",
   CURLHELP_IMPORTANT | CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
  {"    --data-ascii <data>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_PROXY`

```
   "Pick any authentication method",
   CURLHELP_HTTP | CURLHELP_PROXY | CURLHELP_AUTH},
  {"-a, --append",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_SCP`

```
   "Enable SSH compression",
   CURLHELP_SCP | CURLHELP_SSH},
  {"-K, --config <file>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_SFTP`

```
   "Append to target file when uploading",
   CURLHELP_FTP | CURLHELP_SFTP},
  {"    --aws-sigv4 <provider1[:prvdr2[:reg[:srv]]]>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_SMTP`

```
   "Convert LF to CRLF in upload",
   CURLHELP_FTP | CURLHELP_SMTP},
  {"    --crlfile <file>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_SSH`

```
   "Enable SSH compression",
   CURLHELP_SCP | CURLHELP_SSH},
  {"-K, --config <file>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_TELNET`

```
   "Set telnet option",
   CURLHELP_TELNET},
  {"    --tftp-blksize <value>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_TFTP`

```
   "Set TFTP BLKSIZE option",
   CURLHELP_TFTP},
  {"    --tftp-no-options",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_TIMEOUT`

```
   "Maximum time allowed to connect",
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_TLS`

```
   "Load CA certs from the OS",
   CURLHELP_TLS},
  {"    --cacert <file>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_UPLOAD`

```
   "File mode for created files",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_FILE | CURLHELP_UPLOAD},
  {"    --crlf",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CURLHELP_VERBOSE`

```
   "Include response headers in output",
   CURLHELP_IMPORTANT | CURLHELP_VERBOSE},
  {"-k, --insecure",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `CWD`

```
  {"    --ftp-method <method>",
   "Control CWD usage",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Certificate`

```
  {"    --cert-type <type>",
   "Certificate type (DER/PEM/ENG/P12)",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Class`

```
  {"    --ip-tos <string>",
   "Set IP Type of Service or Traffic Class",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Client`

```
  {"-E, --cert <certificate[:password]>",
   "Client certificate file and password",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Compatibility`

```
  {"    --socks5-gssapi-nec",
   "Compatibility with NEC SOCKS5 server",
   CURLHELP_PROXY | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Configure`

```
  {"    --ech <config>",
   "Configure ECH",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Connect`

```
  {"    --abstract-unix-socket <path>",
   "Connect via abstract Unix domain socket",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Control`

```
  {"    --ftp-method <method>",
   "Control CWD usage",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Convert`

```
  {"    --crlf",
   "Convert LF to CRLF in upload",
   CURLHELP_FTP | CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Create`

```
  {"    --create-dirs",
   "Create necessary local directory hierarchy",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Crypto`

```
  {"    --engine <name>",
   "Crypto engine to use",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `cacert`

```
   CURLHELP_TLS},
  {"    --cacert <file>",
   "CA certificate to verify peer against",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `cache`

```
  {"    --alt-svc <filename>",
   "Enable alt-svc with this cache file",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `capath`

```
   CURLHELP_TLS},
  {"    --capath <dir>",
   "CA directory to verify peer against",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `category`

```
   CURLHELP_HTTP | CURLHELP_IMAP | CURLHELP_SMTP},
  {"-h, --help <category>",
   "Get help for commands",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ccc`

```
   CURLHELP_FTP},
  {"    --ftp-ssl-ccc",
   "Send CCC after authenticating",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `cert`

```
  {"    --ca-native",
   "Load CA certs from the OS",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `certificate`

```
  {"    --cacert <file>",
   "CA certificate to verify peer against",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `certificates`

```
  {"    --proxy-cacert <file>",
   "CA certificates to verify proxy against",
   CURLHELP_PROXY | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `certs`

```
  {"    --ca-native",
   "Load CA certs from the OS",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `checks`

```
  {"    --ssl-no-revoke",
   "Disable cert revocation checks (Schannel)",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `cipher`

```
   CURLHELP_TLS},
  {"    --ciphers <list of ciphers>",
   "SSL ciphers to use",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ciphers`

```
   CURLHELP_TLS},
  {"    --ciphers <list of ciphers>",
   "SSL ciphers to use",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ciphersuite`

```
   CURLHELP_PROXY | CURLHELP_TLS},
  {"    --proxy-tls13-ciphers <ciphersuite list>",
   "TLS 1.3 proxy cipher suites",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `clear`

```
  {"    --ftp-ssl-control",
   "Require TLS for login, clear for transfer",
   CURLHELP_FTP | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `client`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --haproxy-clientip <ip>",
   "Set address in HAProxy PROXY",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `clientip`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --haproxy-clientip <ip>",
   "Set address in HAProxy PROXY",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `clobber`

```
   CURLHELP_OUTPUT},
  {"    --no-clobber",
   "Do not overwrite files that already exist",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `cnt`

```
   CURLHELP_HTTP},
  {"    --keepalive-cnt <integer>",
   "Maximum number of keepalive probes",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `code`

```
   CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
  {"    --data-urlencode <data>",
   "HTTP POST data URL encoded",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `command`

```
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
 * build:
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `commands`

```
  {"-h, --help <category>",
   "Get help for commands",
   CURLHELP_IMPORTANT | CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `compare`

```
   CURLHELP_TLS},
  {"    --etag-compare <file>",
   "Load ETag from file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `completion`

```
  {"-w, --write-out <format>",
   "Output FORMAT after completion",
   CURLHELP_VERBOSE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `compressed`

```
   CURLHELP_TLS},
  {"    --compressed",
   "Request compressed response",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `compression`

```
  {"    --compressed-ssh",
   "Enable SSH compression",
   CURLHELP_SCP | CURLHELP_SSH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `concurrency`

```
  {"    --parallel-max <num>",
   "Maximum concurrency for parallel transfers",
   CURLHELP_CONNECTION | CURLHELP_CURL | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `cond`

```
   CURLHELP_CURL},
  {"    --connect-timeout <seconds>",
   "Maximum time allowed to connect",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `condition`

```
  {"-z, --time-cond <time>",
   "Transfer based on a time condition",
   CURLHELP_HTTP | CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `config`

```
   CURLHELP_SCP | CURLHELP_SSH},
  {"-K, --config <file>",
   "Read config from a file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `connect`

```
   CURLHELP_CURL},
  {"    --connect-timeout <seconds>",
   "Maximum time allowed to connect",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `connection`

```
  {"    --doh-insecure",
   "Allow insecure DoH server connections",
   CURLHELP_DNS | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `connections`

```
  {"    --doh-insecure",
   "Allow insecure DoH server connections",
   CURLHELP_DNS | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `connrefused`

```
   CURLHELP_CURL},
  {"    --retry-connrefused",
   "Retry on connection refused (with --retry)",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `const`

```

const struct helptxt helptext[] = {
  {"    --abstract-unix-socket <path>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `content`

```
   CURLHELP_TLS},
  {"-F, --form <name=content>",
   "Specify multipart MIME data",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `continue`

```
   CURLHELP_CONNECTION | CURLHELP_DNS},
  {"-C, --continue-at <offset>",
   "Resumed transfer offset",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `control`

```
   CURLHELP_FTP | CURLHELP_TLS},
  {"    --ftp-ssl-control",
   "Require TLS for login, clear for transfer",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `cookie`

```
   CURLHELP_CONNECTION},
  {"-b, --cookie <data|filename>",
   "Send cookies from string/load from file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `cookies`

```
  {"-b, --cookie <data|filename>",
   "Send cookies from string/load from file",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `create`

```
   CURLHELP_HTTP},
  {"    --create-dirs",
   "Create necessary local directory hierarchy",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `created`

```
  {"    --create-file-mode <mode>",
   "File mode for created files",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_FILE | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `crlf`

```
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_FILE | CURLHELP_UPLOAD},
  {"    --crlf",
   "Convert LF to CRLF in upload",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `crlfile`

```
   CURLHELP_FTP | CURLHELP_SMTP},
  {"    --crlfile <file>",
   "Certificate Revocation list",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `curlrc`

```
  {"-q, --disable",
   "Disable .curlrc",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `curves`

```
   CURLHELP_TLS},
  {"    --curves <list>",
   "(EC) TLS key exchange algorithms to request",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `custom`

```
  {"-H, --header <header/@file>",
   "Pass custom header(s) to server",
   CURLHELP_HTTP | CURLHELP_IMAP | CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## D

### `DER`

```
  {"    --cert-type <type>",
   "Certificate type (DER/PEM/ENG/P12)",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `DNS`

```
   "Connect to host2 instead of host1",
   CURLHELP_CONNECTION | CURLHELP_DNS},
  {"-C, --continue-at <offset>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Details`

```
  {"    --trace-config <string>",
   "Details to log in trace/verbose output",
   CURLHELP_VERBOSE | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Digest`

```
  {"    --digest",
   "HTTP Digest Authentication",
   CURLHELP_PROXY | CURLHELP_AUTH | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Directory`

```
  {"    --output-dir <dir>",
   "Directory to save files in",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Disable`

```
  {"-q, --disable",
   "Disable .curlrc",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Disallow`

```
  {"    --disallow-username-in-url",
   "Disallow username in URL",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Display`

```
  {"-M, --manual",
   "Display the full manual",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `DoH`

```
  {"    --doh-cert-status",
   "Verify DoH server cert status OCSP-staple",
   CURLHELP_DNS | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `data`

```
   CURLHELP_CONNECTION},
  {"-b, --cookie <data|filename>",
   "Send cookies from string/load from file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `debug`

```
  {"    --trace <file>",
   "Write a debug trace to FILE",
   CURLHELP_VERBOSE | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `decoding`

```
  {"    --raw",
   "Do HTTP raw; no transfer decoding",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `default`

```
   CURLHELP_CONNECTION | CURLHELP_CURL},
  {"    --proto-default <protocol>",
   "Use PROTOCOL for any URL missing a scheme",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `delay`

```
   CURLHELP_CURL},
  {"    --retry-delay <seconds>",
   "Wait time between retries",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `delegation`

```
   CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
  {"    --delegation <LEVEL>",
   "GSS-API delegation permission",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `destination`

```
  {"-T, --upload-file <file>",
   "Transfer local FILE to destination",
   CURLHELP_IMPORTANT | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `digest`

```
   CURLHELP_AUTH},
  {"    --digest",
   "HTTP Digest Authentication",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `dir`

```
   CURLHELP_TLS},
  {"    --capath <dir>",
   "CA directory to verify peer against",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `directory`

```
  {"    --capath <dir>",
   "CA directory to verify peer against",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `dirs`

```
   CURLHELP_HTTP},
  {"    --create-dirs",
   "Create necessary local directory hierarchy",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `disable`

```
   CURLHELP_PROXY | CURLHELP_AUTH | CURLHELP_HTTP},
  {"-q, --disable",
   "Disable .curlrc",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `disallow`

```
   CURLHELP_FTP},
  {"    --disallow-username-in-url",
   "Disallow username in URL",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `dist`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `dns`

```
   CURLHELP_CURL},
  {"    --dns-interface <interface>",
   "Interface to use for DNS requests",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `document`

```
  {"-I, --head",
   "Show document info only",
   CURLHELP_HTTP | CURLHELP_FTP | CURLHELP_FILE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `doh`

```
   CURLHELP_DNS},
  {"    --doh-cert-status",
   "Verify DoH server cert status OCSP-staple",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `domain`

```
  {"    --abstract-unix-socket <path>",
   "Connect via abstract Unix domain socket",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `download`

```
  {"    --max-filesize <bytes>",
   "Maximum file size to download",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `dump`

```
   CURLHELP_DNS},
  {"-D, --dump-header <filename>",
   "Write the received headers to <filename>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## E

### `ECH`

```
  {"    --ech <config>",
   "Configure ECH",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `EGD`

```
  {"    --egd-file <file>",
   "EGD socket path for random data",
   CURLHELP_DEPRECATED},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ENG`

```
  {"    --cert-type <type>",
   "Certificate type (DER/PEM/ENG/P12)",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `EPRT`

```
  {"    --disable-eprt",
   "Inhibit using EPRT or LPRT",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `EPSV`

```
  {"    --disable-epsv",
   "Inhibit using EPSV",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ETag`

```
  {"    --etag-compare <file>",
   "Load ETag from file",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Enable`

```
  {"    --alt-svc <filename>",
   "Enable alt-svc with this cache file",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Escape`

```
  {"    --form-escape",
   "Escape form fields using backslash",
   CURLHELP_HTTP | CURLHELP_UPLOAD | CURLHELP_POST},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `early`

```
   CURLHELP_IMPORTANT | CURLHELP_HTTP},
  {"    --fail-early",
   "Fail on first transfer error",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ech`

```
   CURLHELP_HTTP | CURLHELP_FTP},
  {"    --ech <config>",
   "Configure ECH",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `edit`

```
/*
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `effort`

```
   CURLHELP_LDAP},
  {"    --ssl-revoke-best-effort",
   "Ignore missing cert CRL dist points",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `egd`

```
   CURLHELP_TLS},
  {"    --egd-file <file>",
   "EGD socket path for random data",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `email`

```
  {"    --mail-auth <address>",
   "Originator address of the original email",
   CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `enabling`

```
  {"    --ssl",
   "Try enabling TLS",
   CURLHELP_TLS | CURLHELP_IMAP | CURLHELP_POP3 | CURLHELP_SMTP |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `encoded`

```
  {"    --data-urlencode <data>",
   "HTTP POST data URL encoded",
   CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `encoding`

```
   CURLHELP_TLS},
  {"    --tr-encoding",
   "Request compressed transfer encoding",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `engine`

```
   CURLHELP_DEPRECATED},
  {"    --engine <name>",
   "Crypto engine to use",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `eprt`

```
   CURLHELP_CURL},
  {"    --disable-eprt",
   "Inhibit using EPRT or LPRT",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `epsv`

```
   CURLHELP_FTP},
  {"    --disable-epsv",
   "Inhibit using EPSV",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `error`

```
  {"-f, --fail",
   "Fail fast with no output on HTTP errors",
   CURLHELP_IMPORTANT | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `errors`

```
  {"-f, --fail",
   "Fail fast with no output on HTTP errors",
   CURLHELP_IMPORTANT | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `escape`

```
   CURLHELP_SMTP},
  {"    --form-escape",
   "Escape form fields using backslash",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `etag`

```
   CURLHELP_TLS},
  {"    --etag-compare <file>",
   "Load ETag from file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `even`

```
  {"-S, --show-error",
   "Show error even when -s is used",
   CURLHELP_CURL | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `exchange`

```
  {"    --curves <list>",
   "(EC) TLS key exchange algorithms to request",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `exist`

```
  {"    --no-clobber",
   "Do not overwrite files that already exist",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `expect100`

```
   CURLHELP_HTTP},
  {"    --expect100-timeout <seconds>",
   "How long to wait for 100-continue",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `extended`

```
  {"    --xattr",
   "Store metadata in extended file attributes",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `extension`

```
  {"    --no-alpn",
   "Disable the ALPN TLS extension",
   CURLHELP_TLS | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `eyeballs`

```
   CURLHELP_CURL},
  {"    --happy-eyeballs-timeout-ms <ms>",
   "Time for IPv6 before IPv4",
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## F

### `FILE`

```
   "File mode for created files",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_FILE | CURLHELP_UPLOAD},
  {"    --crlf",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `FORMAT`

```
  {"-w, --write-out <format>",
   "Output FORMAT after completion",
   CURLHELP_VERBOSE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Fail`

```
  {"-f, --fail",
   "Fail fast with no output on HTTP errors",
   CURLHELP_IMPORTANT | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `False`

```
  {"    --false-start",
   "Enable TLS False Start",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Fast`

```
  {"    --tcp-fastopen",
   "Use TCP Fast Open",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `File`

```
  {"    --create-file-mode <mode>",
   "File mode for created files",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_FILE | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Follow`

```
  {"-L, --location",
   "Follow redirects",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `fail`

```
   CURLHELP_HTTP | CURLHELP_TIMEOUT},
  {"-f, --fail",
   "Fail fast with no output on HTTP errors",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `false`

```
   CURLHELP_HTTP | CURLHELP_OUTPUT},
  {"    --false-start",
   "Enable TLS False Start",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `fast`

```
  {"-f, --fail",
   "Fail fast with no output on HTTP errors",
   CURLHELP_IMPORTANT | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `fastopen`

```
   CURLHELP_PROXY},
  {"    --tcp-fastopen",
   "Use TCP Fast Open",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `fields`

```
  {"    --form-escape",
   "Escape form fields using backslash",
   CURLHELP_HTTP | CURLHELP_UPLOAD | CURLHELP_POST},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `filename`

```
   CURLHELP_CONNECTION},
  {"    --alt-svc <filename>",
   "Enable alt-svc with this cache file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `files`

```
  {"    --create-file-mode <mode>",
   "File mode for created files",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_FILE | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `filesize`

```
   CURLHELP_CURL},
  {"    --max-filesize <bytes>",
   "Maximum file size to download",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `first`

```
  {"    --fail-early",
   "Fail on first transfer error",
   CURLHELP_CURL | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `flaw`

```
  {"    --proxy-ssl-allow-beast",
   "Allow this security flaw for HTTPS proxy",
   CURLHELP_PROXY | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `following`

```
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
 * build:
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `for`

```
  {"    --create-file-mode <mode>",
   "File mode for created files",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_FILE | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `form`

```
   CURLHELP_TLS},
  {"-F, --form <name=content>",
   "Specify multipart MIME data",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `format`

```
   CURLHELP_CONNECTION},
  {"-w, --write-out <format>",
   "Output FORMAT after completion",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `from`

```
  {"    --ca-native",
   "Load CA certs from the OS",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ftp`

```
   CURLHELP_IMAP},
  {"    --ftp-account <data>",
   "Account data string",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `full`

```
  {"-M, --manual",
   "Display the full manual",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## G

### `GET`

```
  {"-G, --get",
   "Put the post data in the URL and use GET",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `GSS`

```
  {"    --delegation <LEVEL>",
   "GSS-API delegation permission",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Gateway`

```
  {"    --ipfs-gateway <URL>",
   "Gateway for IPFS",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Generate`

```
  {"    --libcurl <file>",
   "Generate libcurl code for this command line",
   CURLHELP_CURL | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Get`

```
  {"-h, --help <category>",
   "Get help for commands",
   CURLHELP_IMPORTANT | CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `gateway`

```
   CURLHELP_CONNECTION},
  {"    --ipfs-gateway <URL>",
   "Gateway for IPFS",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `generated`

```
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
 * build:
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `get`

```
  {"-a, --append",
   "Append to target file when uploading",
   CURLHELP_FTP | CURLHELP_SFTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `given`

```
  {"    --metalink",
   "Process given URLs as metalink XML file",
   CURLHELP_DEPRECATED},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `globbing`

```
  {"-g, --globoff",
   "Disable URL globbing with {} and []",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `globoff`

```
   CURLHELP_HTTP},
  {"-g, --globoff",
   "Disable URL globbing with {} and []",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `greater`

```
  {"-1, --tlsv1",
   "TLSv1.0 or greater",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `gssapi`

```
   CURLHELP_PROXY | CURLHELP_AUTH},
  {"    --socks5-gssapi",
   "Enable GSS-API auth for SOCKS5 proxies",
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## H

### `HAProxy`

```
  {"    --haproxy-clientip <ip>",
   "Set address in HAProxy PROXY",
   CURLHELP_HTTP | CURLHELP_PROXY},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `HASHES`

```
  {"    --proxy-pinnedpubkey <hashes>",
   "FILE/HASHES public key to verify proxy with",
   CURLHELP_PROXY | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `HOST1`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `HOST2`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `HSTS`

```
  {"    --hsts <filename>",
   "Enable HSTS with this cache file",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `HTTP`

```
   "Enable alt-svc with this cache file",
   CURLHELP_HTTP},
  {"    --anyauth",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `HTTPS`

```
  {"    --proxy-cert-type <type>",
   "Client certificate type for HTTPS proxy",
   CURLHELP_PROXY | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `How`

```
  {"    --expect100-timeout <seconds>",
   "How long to wait for 100-continue",
   CURLHELP_HTTP | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `happy`

```
   CURLHELP_CURL},
  {"    --happy-eyeballs-timeout-ms <ms>",
   "Time for IPv6 before IPv4",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `haproxy`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --haproxy-clientip <ip>",
   "Set address in HAProxy PROXY",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hash`

```
  {"    --hostpubmd5 <md5>",
   "Acceptable MD5 hash of host public key",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_SSH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hashes`

```
   CURLHELP_CURL},
  {"    --pinnedpubkey <hashes>",
   "Public key to verify peer against",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `head`

```
   CURLHELP_DNS},
  {"-D, --dump-header <filename>",
   "Write the received headers to <filename>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `header`

```
   CURLHELP_DNS},
  {"-D, --dump-header <filename>",
   "Write the received headers to <filename>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `headers`

```
  {"-D, --dump-header <filename>",
   "Write the received headers to <filename>",
   CURLHELP_HTTP | CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `help`

```
#include "tool_setup.h"
#include "tool_help.h"

```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `helptext`

```

const struct helptxt helptext[] = {
  {"    --abstract-unix-socket <path>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `helptxt`

```

const struct helptxt helptext[] = {
  {"    --abstract-unix-socket <path>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hex`

```
  {"    --trace-ascii <file>",
   "Like --trace, but without hex output",
   CURLHELP_VERBOSE | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hierarchy`

```
  {"    --create-dirs",
   "Create necessary local directory hierarchy",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `host`

```
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
   CURLHELP_CONNECTION | CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `host1`

```
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
   CURLHELP_CONNECTION | CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `host2`

```
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
   CURLHELP_CONNECTION | CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hostname`

```
  {"    --doh-url <URL>",
   "Resolve hostnames over DoH",
   CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hostnames`

```
  {"    --doh-url <URL>",
   "Resolve hostnames over DoH",
   CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hostpubmd5`

```
   CURLHELP_IMPORTANT | CURLHELP_CURL},
  {"    --hostpubmd5 <md5>",
   "Acceptable MD5 hash of host public key",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hostpubsha256`

```
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_SSH},
  {"    --hostpubsha256 <sha256>",
   "Acceptable SHA256 hash of host public key",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hosts`

```
  {"    --location-trusted",
   "As --location, but send auth to other hosts",
   CURLHELP_HTTP | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `hsts`

```
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_SSH},
  {"    --hsts <filename>",
   "Enable HSTS with this cache file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `http0`

```
   CURLHELP_HTTP},
  {"    --http0.9",
   "Allow HTTP 0.9 responses",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `http1`

```
   CURLHELP_HTTP},
  {"-0, --http1.0",
   "Use HTTP 1.0",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `http2`

```
   CURLHELP_HTTP},
  {"    --http2",
   "Use HTTP/2",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `http3`

```
   CURLHELP_HTTP},
  {"    --http3",
   "Use HTTP v3",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## I

### `IPFS`

```
  {"    --ipfs-gateway <URL>",
   "Gateway for IPFS",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `IPv4`

```
  {"    --dns-ipv4-addr <address>",
   "IPv4 address to use for DNS requests",
   CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `IPv6`

```
  {"    --dns-ipv6-addr <address>",
   "IPv6 address to use for DNS requests",
   CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Identity`

```
  {"    --sasl-authzid <identity>",
   "Identity for SASL PLAIN authentication",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Ignore`

```
  {"    --ignore-content-length",
   "Ignore the size of the remote resource",
   CURLHELP_HTTP | CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Include`

```
  {"-i, --include",
   "Include response headers in output",
   CURLHELP_IMPORTANT | CURLHELP_VERBOSE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Inhibit`

```
  {"    --disable-eprt",
   "Inhibit using EPRT or LPRT",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Initial`

```
  {"    --sasl-ir",
   "Initial response in SASL authentication",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Interface`

```
  {"    --dns-interface <interface>",
   "Interface to use for DNS requests",
   CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Interval`

```
  {"    --keepalive-time <seconds>",
   "Interval time for keepalive probes",
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `identity`

```
   CURLHELP_CURL | CURLHELP_TIMEOUT},
  {"    --sasl-authzid <identity>",
   "Identity for SASL PLAIN authentication",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ids`

```
   CURLHELP_VERBOSE | CURLHELP_GLOBAL},
  {"    --trace-ids",
   "Transfer + connection ids in verbose output",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ignore`

```
   CURLHELP_HTTP},
  {"    --ignore-content-length",
   "Ignore the size of the remote resource",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `immediate`

```
   CURLHELP_CONNECTION | CURLHELP_CURL | CURLHELP_GLOBAL},
  {"    --parallel-immediate",
   "Do not wait for multiplexing",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `improve`

```
  {"    --ssl-allow-beast",
   "Allow security flaw to improve interop",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_help.h"
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `incoming`

```
  {"    --etag-save <file>",
   "Parse incoming ETag and save to a file",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `info`

```
  {"-I, --head",
   "Show document info only",
   CURLHELP_HTTP | CURLHELP_FTP | CURLHELP_FILE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `insecure`

```
   CURLHELP_DNS | CURLHELP_TLS},
  {"    --doh-insecure",
   "Allow insecure DoH server connections",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `instead`

```
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
   CURLHELP_CONNECTION | CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `integer`

```
   CURLHELP_HTTP},
  {"    --keepalive-cnt <integer>",
   "Maximum number of keepalive probes",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `interface`

```
   CURLHELP_CURL},
  {"    --dns-interface <interface>",
   "Interface to use for DNS requests",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `interop`

```
  {"    --ssl-allow-beast",
   "Allow security flaw to improve interop",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ipfs`

```
   CURLHELP_CONNECTION},
  {"    --ipfs-gateway <URL>",
   "Gateway for IPFS",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ipv4`

```
   CURLHELP_DNS},
  {"    --dns-ipv4-addr <address>",
   "IPv4 address to use for DNS requests",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `ipv6`

```
   CURLHELP_DNS},
  {"    --dns-ipv6-addr <address>",
   "IPv6 address to use for DNS requests",
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## J

### `JSON`

```
  {"    --json <data>",
   "HTTP POST JSON",
   CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `jar`

```
   CURLHELP_HTTP},
  {"-c, --cookie-jar <filename>",
   "Save cookies to <filename> after operation",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `json`

```
   CURLHELP_CONNECTION | CURLHELP_DNS},
  {"    --json <data>",
   "HTTP POST JSON",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `junk`

```
   CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
  {"-j, --junk-session-cookies",
   "Ignore session cookies read from file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Kerberos`

```
  {"    --krb <level>",
   "Enable Kerberos with security <level>",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `keepalive`

```
   CURLHELP_HTTP},
  {"    --keepalive-cnt <integer>",
   "Maximum number of keepalive probes",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `key`

```
  {"    --curves <list>",
   "(EC) TLS key exchange algorithms to request",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `knowledge`

```
   CURLHELP_HTTP},
  {"    --http2-prior-knowledge",
   "Use HTTP 2 without HTTP/1.1 Upgrade",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `krb`

```
   CURLHELP_TLS},
  {"    --krb <level>",
   "Enable Kerberos with security <level>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## L

### `LEVEL`

```
   CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
  {"    --delegation <LEVEL>",
   "GSS-API delegation permission",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `LPRT`

```
  {"    --disable-eprt",
   "Inhibit using EPRT or LPRT",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Like`

```
  {"    --trace-ascii <file>",
   "Like --trace, but without hex output",
   CURLHELP_VERBOSE | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Limit`

```
  {"    --limit-rate <speed>",
   "Limit transfer speed to RATE",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `List`

```
  {"-l, --list-only",
   "List only mode",
   CURLHELP_FTP | CURLHELP_POP3 | CURLHELP_SFTP | CURLHELP_FILE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Load`

```
  {"    --ca-native",
   "Load CA certs from the OS",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `length`

```
   CURLHELP_HTTP},
  {"    --ignore-content-length",
   "Ignore the size of the remote resource",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `level`

```
   CURLHELP_TLS},
  {"    --krb <level>",
   "Enable Kerberos with security <level>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `libcurl`

```
   CURLHELP_FTP},
  {"    --libcurl <file>",
   "Generate libcurl code for this command line",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `limit`

```
   CURLHELP_CURL | CURLHELP_GLOBAL},
  {"    --limit-rate <speed>",
   "Limit transfer speed to RATE",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `line`

```
  {"    --libcurl <file>",
   "Generate libcurl code for this command line",
   CURLHELP_CURL | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `list`

```
/*
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `listhelp`

```
/*
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `load`

```
  {"-a, --append",
   "Append to target file when uploading",
   CURLHELP_FTP | CURLHELP_SFTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `local`

```
  {"    --create-dirs",
   "Create necessary local directory hierarchy",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `location`

```
   CURLHELP_CONNECTION},
  {"-L, --location",
   "Follow redirects",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `log`

```
  {"    --ftp-ssl-control",
   "Require TLS for login, clear for transfer",
   CURLHELP_FTP | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `login`

```
  {"    --ftp-ssl-control",
   "Require TLS for login, clear for transfer",
   CURLHELP_FTP | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `long`

```
  {"    --expect100-timeout <seconds>",
   "How long to wait for 100-continue",
   CURLHELP_HTTP | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## M

### `MD5`

```
  {"    --hostpubmd5 <md5>",
   "Acceptable MD5 hash of host public key",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_SSH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `MIME`

```
  {"-F, --form <name=content>",
   "Specify multipart MIME data",
   CURLHELP_HTTP | CURLHELP_UPLOAD | CURLHELP_POST | CURLHELP_IMAP |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Mail`

```
  {"    --mail-from <address>",
   "Mail from this address",
   CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Make`

```
  {"-:, --next",
   "Make next URL use separate options",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Maximum`

```
  {"    --connect-timeout <seconds>",
   "Maximum time allowed to connect",
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Multipath`

```
  {"    --mptcp",
   "Enable Multipath TCP",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Must`

```
  {"-n, --netrc",
   "Must read .netrc for username and password",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `mail`

```
   CURLHELP_LDAP},
  {"    --mail-auth <address>",
   "Originator address of the original email",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `make`

```
 *
 * "make listhelp"
 */
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `manual`

```
/*
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `manually`

```
/*
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `max`

```
   CURLHELP_CURL},
  {"    --max-filesize <bytes>",
   "Maximum file size to download",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `md5`

```
   CURLHELP_IMPORTANT | CURLHELP_CURL},
  {"    --hostpubmd5 <md5>",
   "Acceptable MD5 hash of host public key",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `metadata`

```
  {"    --xattr",
   "Store metadata in extended file attributes",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `metalink`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --metalink",
   "Process given URLs as metalink XML file",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `meter`

```
   CURLHELP_DEPRECATED},
  {"    --no-progress-meter",
   "Do not show the progress meter",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `method`

```
  {"    --anyauth",
   "Pick any authentication method",
   CURLHELP_HTTP | CURLHELP_PROXY | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `missing`

```
  {"    --proto-default <protocol>",
   "Use PROTOCOL for any URL missing a scheme",
   CURLHELP_CONNECTION | CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `mode`

```
   CURLHELP_OUTPUT},
  {"    --create-file-mode <mode>",
   "File mode for created files",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `more`

```
  {"-v, --verbose",
   "Make the operation more talkative",
   CURLHELP_IMPORTANT | CURLHELP_VERBOSE | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `mptcp`

```
   CURLHELP_DEPRECATED},
  {"    --mptcp",
   "Enable Multipath TCP",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `multipart`

```
  {"-F, --form <name=content>",
   "Specify multipart MIME data",
   CURLHELP_HTTP | CURLHELP_UPLOAD | CURLHELP_POST | CURLHELP_IMAP |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `multiplexing`

```
  {"    --parallel-immediate",
   "Do not wait for multiplexing",
   CURLHELP_CONNECTION | CURLHELP_CURL | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## N

### `NEC`

```
   "Connect via abstract Unix domain socket",
   CURLHELP_CONNECTION},
  {"    --alt-svc <filename>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `NOT`

```
/*
 * DO NOT edit tool_listhelp.c manually.
 * This source file is generated with the following command in an autotools
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `NPN`

```
  {"    --no-npn",
   "Disable the NPN TLS extension",
   CURLHELP_DEPRECATED},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `NTLM`

```
  {"    --ntlm",
   "HTTP NTLM authentication",
   CURLHELP_AUTH | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `NULL`

```
   CURLHELP_OUTPUT},
  { NULL, NULL, 0 }
};
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Negotiate`

```
  {"    --negotiate",
   "Use HTTP Negotiate (SPNEGO) authentication",
   CURLHELP_AUTH | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## O

### `OAuth`

```
  {"    --oauth2-bearer <token>",
   "OAuth 2 Bearer Token",
   CURLHELP_AUTH | CURLHELP_IMAP | CURLHELP_POP3 | CURLHELP_SMTP |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `OCSP`

```
  {"    --cert-status",
   "Verify server cert status OCSP-staple",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Open`

```
  {"    --tcp-fastopen",
   "Use TCP Fast Open",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Originator`

```
  {"    --mail-auth <address>",
   "Originator address of the original email",
   CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Output`

```
  {"-w, --write-out <format>",
   "Output FORMAT after completion",
   CURLHELP_VERBOSE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## P

### `P12`

```
  {"    --cert-type <type>",
   "Certificate type (DER/PEM/ENG/P12)",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PASV`

```
  {"    --ftp-pasv",
   "Send PASV/EPSV instead of PORT",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PEM`

```
  {"    --cert-type <type>",
   "Certificate type (DER/PEM/ENG/P12)",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PLAIN`

```
  {"    --sasl-authzid <identity>",
   "Identity for SASL PLAIN authentication",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PORT`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PORT1`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PORT2`

```
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
  {"    --connect-to <HOST1:PORT1:HOST2:PORT2>",
   "Connect to host2 instead of host1",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `POST`

```
  {"-d, --data <data>",
   "HTTP POST data",
   CURLHELP_IMPORTANT | CURLHELP_HTTP | CURLHELP_POST | CURLHELP_UPLOAD},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PRET`

```
  {"    --ftp-pret",
   "Send PRET before PASV",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PROTOCOL`

```
  {"    --proto <protocols>",
   "Enable/disable PROTOCOLS",
   CURLHELP_CONNECTION | CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PROTOCOLS`

```
  {"    --proto <protocols>",
   "Enable/disable PROTOCOLS",
   CURLHELP_CONNECTION | CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `PROXY`

```
   "Pick any authentication method",
   CURLHELP_HTTP | CURLHELP_PROXY | CURLHELP_AUTH},
  {"-a, --append",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Parse`

```
  {"    --etag-save <file>",
   "Parse incoming ETag and save to a file",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Pass`

```
  {"-H, --header <header/@file>",
   "Pass custom header(s) to server",
   CURLHELP_HTTP | CURLHELP_IMAP | CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Passphrase`

```
  {"    --pass <phrase>",
   "Passphrase for the private key",
   CURLHELP_SSH | CURLHELP_TLS | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Perform`

```
  {"-Z, --parallel",
   "Perform transfers in parallel",
   CURLHELP_CONNECTION | CURLHELP_CURL | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Pick`

```
  {"    --anyauth",
   "Pick any authentication method",
   CURLHELP_HTTP | CURLHELP_PROXY | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Private`

```
  {"    --key <key>",
   "Private key filename",
   CURLHELP_TLS | CURLHELP_SSH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Process`

```
  {"    --metalink",
   "Process given URLs as metalink XML file",
   CURLHELP_DEPRECATED},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Proxy`

```
  {"    --haproxy-clientip <ip>",
   "Set address in HAProxy PROXY",
   CURLHELP_HTTP | CURLHELP_PROXY},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Public`

```
  {"    --pinnedpubkey <hashes>",
   "Public key to verify peer against",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Put`

```
  {"-G, --get",
   "Put the post data in the URL and use GET",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## R

### `RANGE`

```
  {"    --local-port <range>",
   "Use a local port number within RANGE",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `RATE`

```
  {"    --limit-rate <speed>",
   "Limit transfer speed to RATE",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `RCPT`

```
  {"    --mail-rcpt-allowfails",
   "Allow RCPT TO command to fail",
   CURLHELP_SMTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Read`

```
  {"-K, --config <file>",
   "Read config from a file",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Referrer`

```
  {"-e, --referer <URL>",
   "Referrer URL",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Remove`

```
  {"    --remove-on-error",
   "Remove output file on errors",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Request`

```
  {"    --compressed",
   "Request compressed response",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Require`

```
  {"    --ftp-ssl-control",
   "Require TLS for login, clear for transfer",
   CURLHELP_FTP | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Resolve`

```
  {"    --doh-url <URL>",
   "Resolve hostnames over DoH",
   CURLHELP_DNS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Resumed`

```
  {"-C, --continue-at <offset>",
   "Resumed transfer offset",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Retrieve`

```
  {"-r, --range <range>",
   "Retrieve only the bytes within RANGE",
   CURLHELP_HTTP | CURLHELP_FTP | CURLHELP_SFTP | CURLHELP_FILE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Retry`

```
  {"    --retry <num>",
   "Retry request if transient problems occur",
   CURLHELP_CURL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Revocation`

```
  {"    --crlfile <file>",
   "Certificate Revocation list",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## S

### `SASL`

```
  {"    --sasl-authzid <identity>",
   "Identity for SASL PLAIN authentication",
   CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SHA256`

```
  {"    --hostpubsha256 <sha256>",
   "Acceptable SHA256 hash of host public key",
   CURLHELP_SFTP | CURLHELP_SCP | CURLHELP_SSH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SOCKS4`

```
  {"    --socks4 <host[:port]>",
   "SOCKS4 proxy on given host + port",
   CURLHELP_PROXY},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SOCKS4a`

```
  {"    --socks4a <host[:port]>",
   "SOCKS4a proxy on given host + port",
   CURLHELP_PROXY},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SOCKS5`

```
  {"    --socks5 <host[:port]>",
   "SOCKS5 proxy on given host + port",
   CURLHELP_PROXY},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SPNEGO`

```
  {"    --negotiate",
   "Use HTTP Negotiate (SPNEGO) authentication",
   CURLHELP_AUTH | CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SSH`

```
  {"    --compressed-ssh",
   "Enable SSH compression",
   CURLHELP_SCP | CURLHELP_SSH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SSL`

```
  {"    --ciphers <list of ciphers>",
   "SSL ciphers to use",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SSLv2`

```
  {"-2, --sslv2",
   "SSLv2",
   CURLHELP_DEPRECATED},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `SSLv3`

```
  {"-3, --sslv3",
   "SSLv3",
   CURLHELP_DEPRECATED},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Save`

```
  {"-c, --cookie-jar <filename>",
   "Save cookies to <filename> after operation",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Schannel`

```
  {"    --ssl-auto-client-cert",
   "Use auto client certificate (Schannel)",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Send`

```
  {"-b, --cookie <data|filename>",
   "Send cookies from string/load from file",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Server`

```
  {"    --login-options <options>",
   "Server login options",
   CURLHELP_IMAP | CURLHELP_POP3 | CURLHELP_SMTP | CURLHELP_AUTH |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Service`

```
  {"    --ip-tos <string>",
   "Set IP Type of Service or Traffic Class",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Set`

```
  {"    --ftp-ssl-ccc-mode <active/passive>",
   "Set CCC mode",
   CURLHELP_FTP | CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Show`

```
  {"-I, --head",
   "Show document info only",
   CURLHELP_HTTP | CURLHELP_FTP | CURLHELP_FILE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Silent`

```
  {"-s, --silent",
   "Silent mode",
   CURLHELP_IMPORTANT | CURLHELP_VERBOSE},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Skip`

```
  {"    --ftp-skip-pasv-ip",
   "Skip the IP address for PASV",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Specify`

```
  {"-F, --form <name=content>",
   "Specify multipart MIME data",
   CURLHELP_HTTP | CURLHELP_UPLOAD | CURLHELP_POST | CURLHELP_IMAP |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Start`

```
  {"    --false-start",
   "Enable TLS False Start",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Stop`

```
  {"-Y, --speed-limit <speed>",
   "Stop transfers slower than this",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Store`

```
  {"    --xattr",
   "Store metadata in extended file attributes",
   CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `String`

```
  {"    --ftp-alternative-to-user <command>",
   "String to replace USER [name]",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Suppress`

```
  {"    --suppress-connect-headers",
   "Suppress proxy CONNECT response headers",
   CURLHELP_PROXY},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## T

### `TCP`

```
  {"    --mptcp",
   "Enable Multipath TCP",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `TCP_NODELAY`

```
  {"    --tcp-nodelay",
   "Set TCP_NODELAY",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `TFTP`

```
  {"    --tftp-blksize <value>",
   "Set TFTP BLKSIZE option",
   CURLHELP_TFTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `TLS`

```
   "Load CA certs from the OS",
   CURLHELP_TLS},
  {"    --cacert <file>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `TLSv1`

```
  {"    --proxy-tlsv1",
   "TLSv1 for HTTPS proxy",
   CURLHELP_PROXY | CURLHELP_TLS | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Time`

```
  {"    --happy-eyeballs-timeout-ms <ms>",
   "Time for IPv6 before IPv4",
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Token`

```
  {"    --oauth2-bearer <token>",
   "OAuth 2 Bearer Token",
   CURLHELP_AUTH | CURLHELP_IMAP | CURLHELP_POP3 | CURLHELP_SMTP |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Traffic`

```
  {"    --ip-tos <string>",
   "Set IP Type of Service or Traffic Class",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Transfer`

```
  {"-z, --time-cond <time>",
   "Transfer based on a time condition",
   CURLHELP_HTTP | CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Trigger`

```
  {"-y, --speed-time <seconds>",
   "Trigger 'speed-limit' abort after this time",
   CURLHELP_CONNECTION | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Try`

```
  {"    --ssl",
   "Try enabling TLS",
   CURLHELP_TLS | CURLHELP_IMAP | CURLHELP_POP3 | CURLHELP_SMTP |
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Type`

```
  {"    --ip-tos <string>",
   "Set IP Type of Service or Traffic Class",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## U

### `URL`

```
   "Connect via abstract Unix domain socket",
   CURLHELP_CONNECTION},
  {"    --alt-svc <filename>",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `URLs`

```
  {"    --metalink",
   "Process given URLs as metalink XML file",
   CURLHELP_DEPRECATED},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `USER`

```
  {"    --ftp-alternative-to-user <command>",
   "String to replace USER [name]",
   CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Unix`

```
  {"    --abstract-unix-socket <path>",
   "Connect via abstract Unix domain socket",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Upgrade`

```
  {"    --http2-prior-knowledge",
   "Use HTTP 2 without HTTP/1.1 Upgrade",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Use`

```
  {"-0, --http1.0",
   "Use HTTP 1.0",
   CURLHELP_HTTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `User`

```
  {"    --socks5-basic",
   "Username/password auth for SOCKS5 proxies",
   CURLHELP_PROXY | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Username`

```
  {"    --socks5-basic",
   "Username/password auth for SOCKS5 proxies",
   CURLHELP_PROXY | CURLHELP_AUTH},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## V

### `VERSION`

```
   CURLHELP_HTTP | CURLHELP_FTP},
  {"    --tls-max <VERSION>",
   "Maximum allowed TLS version",
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `VLAN`

```
  {"    --vlan-priority <priority>",
   "Set VLAN priority",
   CURLHELP_CONNECTION},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Verify`

```
  {"    --cert-status",
   "Verify server cert status OCSP-staple",
   CURLHELP_TLS},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Wait`

```
  {"    --retry-delay <seconds>",
   "Wait time between retries",
   CURLHELP_CURL | CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Where`

```
  {"    --stderr <file>",
   "Where to redirect stderr",
   CURLHELP_VERBOSE | CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_listhelp_c_docs.md)

### `Write`

```
  {"-D, --dump-header <filename>",
   "Write the received headers to <filename>",
   CURLHELP_HTTP | CURLHELP_FTP},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## X

### `XML`

```
  {"    --metalink",
   "Process given URLs as metalink XML file",
   CURLHELP_DEPRECATED},
```

[↑ Back to docs](tool_listhelp_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_listhelp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
