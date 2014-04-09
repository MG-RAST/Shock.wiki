Building:
---------
Shock (requires mongodb=>2.0.3, go=>1.1.0 [golang.org](http://golang.org/), git, mercurial, bazaar):

    go get github.com/MG-RAST/Shock/...

Built binary will be located in env configured $GOPATH or $GOROOT depending on the Go configuration.

Configuration:
--------------
The Shock configuration file is in INI file format. There is a template of the config file located at the root level of the repository.

Running:
--------------
To run:
  
    shock-server -conf <path_to_config_file>
