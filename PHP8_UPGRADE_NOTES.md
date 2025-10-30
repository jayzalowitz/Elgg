# Elgg 1.8 PHP 8.x Compatibility Upgrade

## Overview
This update modernizes Elgg 1.8-svn to be compatible with PHP 8.x by replacing deprecated MySQL and POSIX regex functions.

## Date
2025-10-30

## Version
Updated from `1.8-svn` (2011032000) to `1.8-svn-php8-compatible` (2011032001)

## Critical Changes

### 1. MySQL to MySQLi Migration
**Problem**: The deprecated `mysql_*` extension was removed in PHP 7.0.
**Solution**: Migrated all database operations to use the `mysqli_*` extension.

#### Files Modified:

**Core Database Layer:**
- `engine/lib/database.php`
  - `mysql_connect()` → `mysqli_connect()`
  - `mysql_select_db()` → Integrated into `mysqli_connect()` 4th parameter
  - `mysql_query()` → `mysqli_query()` (parameter order reversed)
  - `mysql_fetch_object()` → `mysqli_fetch_object()`
  - `mysql_errno()` → `mysqli_errno()`
  - `mysql_error()` → `mysqli_error()`
  - `mysql_insert_id()` → `mysqli_insert_id()`
  - `mysql_affected_rows()` → `mysqli_affected_rows()`
  - `mysql_real_escape_string()` → `mysqli_real_escape_string()` (parameter order reversed)

**Configuration:**
- `engine/lib/configuration.php`
  - Updated database connection check to use mysqli functions

**Cache Handler:**
- `engine/handlers/cache_handler.php`
  - Updated to use mysqli for cache database queries
  - `mysql_free_result()` → `mysqli_free_result()`
  - `mysql_close()` → `mysqli_close()`

**Upgrade Scripts:**
- `engine/lib/upgrades/2010033101.php` - UTF8 upgrade
- `engine/lib/upgrades/2010060401.php` - Notification relationships
- `engine/lib/upgrades/2010061501.php` - UTF8 usernames and file merging
- `engine/lib/upgrades/2010071001.php` - Profile image rename
- `engine/lib/upgrades/2010071002.php` - Notification updates
- `engine/lib/upgrades/2009102801.php` - File location upgrade
- `engine/lib/upgrades/2010111501.php` - Validation metadata

### 2. Deprecated POSIX Regex Functions
**Problem**: POSIX regex functions (`ereg`, `eregi`, `split`) were removed in PHP 7.0.
**Solution**: Replaced with PCRE equivalents.

#### Files Modified:

- `engine/lib/mb_wrapper.php`
  - `elgg_split()`: Changed fallback from `split()` to `preg_split()`
  - Added pattern delimiter wrapping for PCRE compatibility

- `engine/lib/filestore.php`
  - `get_dir_size()`: Changed `eregi("^\.{1,2}$", $file)` to `preg_match("/^\.{1,2}$/i", $file)`

## Important Notes

### Parameter Order Changes
The mysqli extension **reverses parameter order** compared to mysql:
- `mysql_query($query, $link)` → `mysqli_query($link, $query)`
- `mysql_real_escape_string($string)` → `mysqli_real_escape_string($link, $string)`

### Database Connection
The new mysqli connection combines host, user, password, AND database:
```php
// Old:
$link = mysql_connect($host, $user, $pass);
mysql_select_db($dbname, $link);

// New:
$link = mysqli_connect($host, $user, $pass, $dbname);
```

### Regex Pattern Conversion
POSIX regex patterns need PCRE delimiters:
```php
// Old:
eregi("^\.{1,2}$", $file)

// New:
preg_match("/^\.{1,2}$/i", $file)
```

## Testing Recommendations

1. **Database Operations**: Test all CRUD operations thoroughly
2. **User Authentication**: Verify login/logout functionality
3. **File Operations**: Check file uploads and directory scanning
4. **Cache System**: Ensure CSS/JS caching works correctly
5. **Upgrade Scripts**: If running upgrades, monitor them carefully

## Known Limitations

### Not Updated:
- **Test Files**: `engine/tests/objects/users.php` and `engine/tests/objects/metadata.php` still contain mysql_* functions (test-only code)
- **JavaScript Libraries**: jQuery 1.5 and jQuery UI 1.8.9 remain (consider upgrading to 1.12.4 and 1.12.1 respectively for security)

### Compatibility:
- This version now requires **PHP 7.0+** (mysqli extension)
- Tested with PHP 8.4.13
- MySQL 5.0+ or MariaDB equivalent required

## Rollback Instructions

If issues occur, you can revert by:
1. Checking out the previous commit
2. Ensuring your PHP version is 5.x (not recommended due to security)

## Future Recommendations

1. **Migrate to Modern Elgg**: Consider upgrading to Elgg 6.x for long-term support
2. **Update JavaScript**: Upgrade jQuery and related libraries for security
3. **Code Modernization**: Consider adopting PSR standards and namespaces
4. **Database Abstraction**: Consider PDO for better database portability
5. **Error Handling**: Implement proper error handling for mysqli connection failures

## Security Notes

- All database escaping functions have been preserved through mysqli equivalents
- UTF-8 handling remains intact
- SQL injection protections maintained through `mysqli_real_escape_string()`

## Contributors

- Automated migration to PHP 8.x compatibility (2025-10-30)

## References

- [PHP mysql to mysqli Migration Guide](https://www.php.net/manual/en/mysqli.overview.php)
- [PCRE Patterns](https://www.php.net/manual/en/reference.pcre.pattern.syntax.php)
- [Elgg Documentation](https://elgg.org/)
