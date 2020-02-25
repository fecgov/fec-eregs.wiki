### --[1] install connect-to-service plugin (after install cf CLI) 
(on Mac)

`cf install-plugin https://github.com/18F/cf-service-connect/releases/download/1.1.0/cf-service-connect-darwin-amd64`

To uninstall a plugin, run this command:
`cf uninstall-plugin <plugin name>`


### --[2] create new db service
`cf create-service aws-rds medium-psql-redundant <service_name>`

### --[3] connect the existing db to dump file (leave this open)
`cf connect-to-service -no-client <app_name> <existing_service_name>`


### --[4] (open separated terminal) dump the existing db file to local
`pg_dump -F c --no-acl --no-owner -f fec_eregs_prod_<date>.dump postgres://<username>:<password>@<host>:<port>/<name>`

###  --[5] bind new db service to app (init bind, don't restage)
`cf bind-service <app_name> <service_name>`


### --[6]connect new db service
`cf connect-to-service -no-client <app_name> <new_service_name>`


### --[7] restore data into new db((ignore 3 extension warnings)
`pg_restore --dbname postgres://<username>:<password>@<host>:<port>/<name> --no-acl --no-owner <file name>`


### --[8] switch bind app to new db 
modify manifest_<space>.yml file and push 
