### Check MySQL Status
```
brew services list

brew info mysql
mysql --version
```

### Check Available Versions
```
brew search mysql@
```

### Check Previously Installed Versions
```
brew list --versions mysql
```

### Install MySQL
```
brew install mysql
brew install mysql@8.4
```

### Start MySQL
```
brew services start mysql
brew services start mysql@8.4
```

### Stop MySQL
```
brew services stop mysql
brew services stop mysql@8.4
```

### Restart MySQL
```
brew services restart mysql
```

### Manually Start MySQL
```
mysql.server start
```

### Switch Between Versions Using `brew link`
```
brew unlink mysql
brew link mysql@5.7
```

### Log into MySQL and Check Version
```
mysql -u root
mysql -u root -p

SELECT VERSION();
```