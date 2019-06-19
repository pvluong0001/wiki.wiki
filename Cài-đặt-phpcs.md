# Hướng dẫn cài đặt phpcs hỗ trợ code style psr2
- Cài đặt package squizlabs/php_codesniffer
**composer require --dev squizlabs/php_codesniffer**
- Thêm file cấu hình **phpcs.xml**

```xml
<?xml version="1.0"?>
<ruleset name="PSR2">
    <description>The PSR2 coding standard.</description>
    <rule ref="PSR2"/>
    <file>app/</file>
    <exclude-pattern>vendor</exclude-pattern>
    <exclude-pattern>resources</exclude-pattern>
    <exclude-pattern>database/</exclude-pattern>
    <exclude-pattern>storage/</exclude-pattern>
    <exclude-pattern>node_modules/</exclude-pattern>
</ruleset>
```

- Trong đó node **file** là đường dẫn thư mục code cần check code style
- Để kiểm tra code convention -> thực thi câu lệnh
**./vendor/bin/phpcs**

## Tài liệu về code style psr2:
* https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md
* https://www.php-fig.org/psr/psr-2/