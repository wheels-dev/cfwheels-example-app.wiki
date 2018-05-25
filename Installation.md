## Installation

 - Download/Clone Repo
 - Setup a local mySQL database called `exampleapp`
 - In commandbox, ensure you've got the latest version of the cfwheels CLI
 - `$ install cfwheels-cli`
 - Start the server `$ start`
 - You will get an error, that's fine.
 - Add the datasource to `/lucee/admin/server.cfm`
 - Navigate to `http://127.0.0.1:60050/rewrite.cfm?controller=wheels&action=wheels&view=migrate`
 - Select the Migrations Tab
 - Click `Migrate to Latest`
 - Reload the application by visiting `http://127.0.0.1:60050/?reload=true&password=changeme`
