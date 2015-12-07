# NYPL warper wiki

### Quick login/changes to server

Basic access to the server:

```bash
ssh entropy@maps.nypl.org
[password]
sudo su - warper
[password]
cd /home/warper/nypl-warper/nypl-warper
```

Enter the Rails console:

`RAILS_ENV=production rails c`

If changes to the code need to be deployed:

```bash
git pull nypl master
touch tmp/restart.txt
sudo service apache2 restart
```

## New features since rails 2.3 version

### Reversion button for admins.

All reversions done by trained expert admin users. These admins should understand the system before use.

Warper activity and versioning uses different library now. (Paper Trail)
Each add, edit and delete of a GCP in addition to keeping a version of itself, creates a version for the map it belongs to.

Admins can see: All Activity. User’s Activity, All Map Activity, Specific Map Activity

An admin can revert all the points of a map at a specific version, and revert a particular GCP,

Note: Paper Trail’s tables can bloat out the database as it keeps the entire object instead of just the changes.

You can reduce the size of this table if it causes problems by e.g.one of the following.

    sql> delete from versions where created_at < 2010-06-01;
    Rails Console : PaperTrail::Version.delete_all ["created_at < ?", 1.week.ago]



### Patching and upgrading application

nypl-warper software was upgraded from Ruby 1.8 and Rails 2.3 to Ruby 2.2 and Rails 4.2

Postgres was updated from 8.1 to 9.2

Also hard upgrades were required for the postgis databases.

Legacy.sql was needed for the geoserver databases.

To new way to enter the Rails Console  is “RAILS_ENV=production rails c”

When assets are changed, they have to be precompiled.

The new way to change assets:

    rake assets:clobber RAILS_ENV=production
    rake assets:precompile

The mapscans table has been renamed to maps. Multiple additional design and UI improvements have been made, including rounded corners!

Basic responsive behaviour was added to tabs, so that tabs either disappear or get smaller if the width of the browser gets narrower, instead of the tabs stacking up on each other.


### Freeze site to all updates and Site-wide Alerting

The following are application.yml config settings:

    # Application status. OVerrides site-admin specified value
    #   possible values are:
    #   :online     - online and operating normally
    #   :offline    - site offline
    #   :read_only  - site in read-only mode. Only site admins have full functions
    status: :online
    read_only_text: "The site is currently in read-only mode while essential maintenance work is being carried out."

A server admin can set the status to :offline and website admins can set the status to :readonly and back to :online
The read_only_text is the default message shown when in read only mode. A website admin can override this in the site status page to give a custom message.

If the website is in :offline, no logins by any users can be performed, and a message displayed. Calls for maps show a simple offline image.

If a website is :read_only only admins can log in and change stuff. All other users can view things but they cannot change things. If the server admin has set the config to :read_only a website admin cannot change it back to online via the application.
A website admin can access the site status page the admin page


### Import all new maps via button or cron

The previous import rake task has been incorporated into an Imports section in the application by a logged in user. The rake tasks suitable for use in cron tasks now utilise this new model.

The admin can add a map, a layer and a range of maps.

All imports get their own log file.

The admin creates an import and can edit it before running it.

Running an import for a map and layer occurs synchronously, and the admin will wait a couple of seconds and see the result.

Creating an import for latest counts the number of maps it would import. Editing that import before running it updates this counter.

Running an import for “latest” - a range of maps (using since and until parameters) is asynchronously, in the background. The admin has to wait and can refresh the page and see the updated specific log file.

The count_latest task was added:

    RAILS_ENV=development rake map:repo:count_latest since=2012-09-16 until=2013-01-01 

This task counts the number of maps to be added for an import_latest operation

### Surfacing date metadata

Dates for maps are parsed from the NYPL repo responses and added to the map object where possible.
A custom rake task to update the years for maps with no year has been added

    rake map:repo:update_map_year

Running the task will output years with problems

Note: several maps from the repo have bad formatted dates, and can be fixed via the database or console. These maps can skew the min and max of the time slider.


### Add year metadata to maps search with year. yearslider

Years are now shown in the maps list, can be sorted by and searched between two ranges.

Geosearch is also enabled with year range searches

The params for searching between dates are to=1923 and from=1953

The min and max ranges of the time slider for both maps and layers comes from the Min and Max of all the _maps_ in the database.



### Bot detection, lockdown of activity

A request throttling and user flagging system was added. The config:

    #throttling for destructive requests
    #note that redis needs to be running for throttling to work
    enable_throttling: true
    # throttle_limit is the number of requests and throttle_period is the number of seconds that the requests can occur
    throttle_limit: 5
    throttle_period: 10
    #throttle_delay is the number of seconds to add to the response on a throttled logged in call
    throttle_delay: 2

The feature can be enabled and disabled. The throttle limit is the number of requests over which the request will be throttled. The throttle period is the number of seconds in which the limit can occur within. For example a throttle_limit of 12 and a throttle_period of 60 allows less than 12 requests in a 60 seconds period.

Requests that are throttles are allowed through to the warper. Throttle_delay adds a second delay to the response with the aim to frustrate and limit attacks.

The following requests are throttled:

* calls to login to limit brute force guessing of user passwords
* all PUT and POST and DELETE requests to change maps, and change control points

In addition an admin test GET request /warper/admin/throttle_test is also throttled

Attackers get identified via their IP Address and User Agent.

If a user is logged in, the user will get a Flag assigned to them with details of the throttle. When this occurs, all administrators on the site will get an email sent to them

Admins can close and delete flags. Closed flags are like “mark as read”. A user with a flag cannot get another flag. A user with a deleted flag can get another flag.

Note: schools or workshops using the same computer set up could experience throttling if the same ip and browser user agent is used. 

Redis needs to be running locally in order for this to work. (It would be possible to make it work with a file cache, ruby memory cache and memcache)




### Nypl database backups

Two rake tasks were created. One to dump the database of the environment  to the db directory and one to dump the database and save it to an S3 bucket.

    rake warper:dump_db         # PostgreSQL database dump to db directory
    rake warper:s3_backup_db    # Dump and backup to S3 Bucket


The following is need for the application config:

    s3_db_access_key_id: "key"
    s3_db_secret_access_key: "secret"
    s3_db_bucket_name: "bucket"
    s3_db_bucket_path: "optional folder"

A cron job is set up to run the warper:s3_backup_db overnight currently

### Publish maps/layers to s3

A new feature for publishing maps and layers using tilestache was developed.

The config keys:

    s3_tiles_access_key_id: "key"
    s3_tiles_secret_access_key: "secret"
    s3_tiles_bucket_name: "bucket"
    s3_tiles_bucket_path: "optional_path"
    s3_tiles_max_zoom: "21"
    tilestache_path: "/path/to/TileStache"

Tilestache should be installed on the server, and the path to that which the user running the application (warper on maps01)  can execute.

Tilestache will crawl the tiles endpoint and send these tiles to the s3 bucket along with a tilejson spec file. The Tilestache process runs at a lower priority than the Rails application.


### Inset maps

Maps can now have inset maps created from them. A map can list all the inset maps it has, and an inset map has a link back to it’s parent map. No control points are transferred across, and a copy of the original image image is used. 

Inset maps are also distinguished by a prefix to it’s title such as “Inset of: Plate 235 of Brookyln..” But the actual title of the object in the database stays the same
Inset maps get a new UUID, such as inset-58-06-08-172004-861

### Increased user activity visibility

User stats have been improved showing stats of a users activity in the last hour, day, week, month and all time.
Users can be sorted according to when they signed up now.

Maps will now show the last user responsible for it a list of some other users responsible
If no other users are there, or the map is untouched, a call to action is shown

Ip addresses and user agents of all requests by a user are stored in the user activity, and are visible only by admins
Users logged in via social oauth logins are also differentiated from email logins

### Search by text

Items can now be searched by “text” in the text box (they can still be searched with title and description separately via the API)

This searches across both text and description together. 


### Social Authentication

Features to enable users to login and sign up via Facebook, Github, Twitter and Google were added. This uses Devise Omniauth strategies and mostly uses Oauth. 



### Admin page

Admin navigation menu  /warper/admin  has been consolidated to one page

The following entries:
* All Activity
*     All Comments
*     Imports
*     User Stats
*     Administer Users
*     Read Only / Site Status
*     User Flags

