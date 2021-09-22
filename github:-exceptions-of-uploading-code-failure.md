### 1、Git Pull Failed: fatal: refusing to merge unrelated histories
**solution：**  git pull origin master --allow-unrelated-histories

### 2、OpenSSL SSL_connect: SSL_ERROR_SYSCALL in connection to github.com:443
**solution：** git config --global --unset http.proxy

### 3、OpenSSL SSL_read: Connection was reset, errno 10054
**solution：** git config --global http.sslVerify "false"