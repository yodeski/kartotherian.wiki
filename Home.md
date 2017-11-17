Welcome to the kartotherian wiki!
## Installing postgres - postgis

`sudo apt-get install postgresql postgresql-contrib postgis postgresql-9.3-postgis-2.1`

`sudo -u postgres -i`
`createuser username # answer yes for superuser (although this isn't strictly necessary)`
`createdb -E UTF8 -O username gis`
`exit`

### Create a Unix user for this user, too, choosing a password when prompted:

`sudo useradd -m username`
`sudo passwd username`

### Set up PostGIS on the PostgreSQL database (again, substitute your username for username below):

`sudo -u postgres psql`
`\c gis`
`CREATE EXTENSION postgis;`
`CREATE EXTENSION hstore;`
`ALTER TABLE geometry_columns OWNER TO username;`
`ALTER TABLE spatial_ref_sys OWNER TO username;`
`\q`
`exit`

`osm2pgsql -d appgis -E 4326 --hstore ~/path/to/data.osm.pbf`

(if low memory, try running with --slim. To see if osm2psq crash because of memor, run: `dmesg`)