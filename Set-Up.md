Welcome to the wiki!

# Environment Set Up
=====
----
install mongodb
----
``` 
brew update
brew install mongodb
brew install mercurial
sudo mongod
```

----
Set up Golang
----
``` 
download and install golang from https://golang.org/dl/
export GOPATH=$(pwd)/rest_golang  (absolute path)
cd rest_golang/src/rest/server
go get (compile project)
```

----
Launch Server
----
``` 
cd $GOPATH
sudo ./bin/server
```

----
Open MongoDB
----
``` 
mongo
show dbs
use rest
show collections
```