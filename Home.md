Shock Client Command Line Interface:

This is the output from the shock-client help command.

# shock-client help 
Usage: shock-client <command> [options...] [args..]
Global Options:
    -conf                       Config file location (default ~/.shock-client.cfg)

Commands:
help                            This help message
create [options...]
    -attributes=<i>             JSON formated attribute file
                                Note: Attributes will replace all current attributes
    Mutualy exclusive options:
    -full=<u>                   Path to file
    -parts=<p>                  Number of parts to be uploaded
    -virtual_file=<s>           Comma seperated list of node ids
    -remote_path=<p>            Remote file path
    
pcreate [options...]
    -full=<u>                   Path to file
    -threads=<i>                number of threads to use for uploading (default 4)
    
    Note: parallel uploading for the whole file.

update [options...] <id>
    -part=<p> -file=<f>         The part number to be uploaded and path to file
                                Note: parts must be set
    Note: With the inclusion of part update options are the same as create.
    
get <id>
    
download [options...] <id> [<output>]
    -index=<i>                  Name of index (must be used with -parts)
    -parts={p}                  Part(s) from index, may be a range eg. 1-10
    -index_options=<o>          Additional index options. Varies by index type
    
    Note: if output is not present the download will be written to stdout.
    
pdownload [options...] <id> [<output>]
    -threads=<i>                number of threads to use for downloading (default 4)
    
    Note: parallel download for the whole file. if output is not present the download will 
          be written to a file named as the shock node id.
    
acl <add/rm> <all/read/write/delete> <users> <id>
    Note: users are in the form of comma delimited list of email address or uuids 

chown <user> <id>
    Note: user is email address or uuid 

auth show                       Displays username of currently authenticated user
     set                        Prompts for user authentication and store credentials 
     set-token <token>          Stores credentials from token
     unset                      Deletes stored credentials


2. Setting up the shock-client.cfg file.

There is an example shock client configuration file in the top level directory of the Shock repository.

[Cache]
dir=/tmp

# server is the location of the running shock server.
[Server]
url=http://shock.example.com

[Auth]
# defaults to local user management with basis auth
#type=basic

# comment line above and uncomment below to use Globus Online as auth provider
type=globus 
token_url=https://nexus.api.globusonline.org/goauth/token?grant_type=client_credentials
profile_url=https://nexus.api.globusonline.org/users

