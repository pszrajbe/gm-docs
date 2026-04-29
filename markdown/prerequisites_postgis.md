#### Prerequisites {#t750358 .heading4}

PostGIS connections do not require client software. The PostGIS data
server will be installed whether PostgreSQL/PostGIS is present or not. A
PostGIS database must already exist and must have the required metadata
tables before a PostGIS read-write connection can be made. The data
server has full read-write capability, but the ability to access and
edit database objects is controlled by the privileges on the login
account used for the database connection. Read-only connection can be
made without GeoMedia metadata information.
