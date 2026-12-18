# Linux server administration services

```mermaid
flowchart TB
    ADMIN[Administrator] --> SSH[SSH remote access]
    ADMIN --> YUM[YUM package management]
    ADMIN --> USER[Users, groups and permissions]
    CLIENT[Network clients] --> FTP[FTP service]
    CLIENT --> NFS[NFS shared directories]
    BROWSER[Web browser] --> HTTP[HTTP web server]
    SSH --> OS[RHEL 7 server]
    YUM --> OS
    USER --> OS
    FTP --> OS
    NFS --> OS
    HTTP --> OS
```

Conceptual view of the Linux administration areas documented in this project.
