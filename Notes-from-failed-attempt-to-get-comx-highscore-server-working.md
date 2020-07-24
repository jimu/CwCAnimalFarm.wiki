
High Score server here: [comx highscore-server](https://github.com/coxm/highscore-server)

Steps to implement on Centos 8:
- Clone the repository  
    `git clone https://github.com/coxm/highscore-server.git`  
    `cd highscore-server`

- Install the dependencies  
    `npm install`
    `npm install sqlite3`
    `npm install knex`

- Install knex cli tool.  This is a generic database interface between javascript and any number of SQL database backends  
    `sudo npm -g install knex`

- Install sqlite3
  `sudo dnf install sqlite`

- Construct the database  
    `cd example`
    `sqlite dev.sqlite3` -- database file defined in ./knexfile.js
    sqlite> `create table context (id int, name varchar(16), api_key varchar(16));`
    sqlite> `insert into context values (1, 'My Game Title', 'keyx3422xyza3445');`
    Ctrl+D
    `ln -s ../migrations migrations`
    `knex migrate:latest --env=development`

- Start the server on port 8080 and listen for requests to osaka.jimu.net
    `PORT=8080 HOST=osaka.jimu.net node index.js`

- Open firewall port 8080  
    `firewall-cmd --zone dmz --add-port 8080/tcp`
    `firewall-cmd --zone dmz --add-port 8080/tcp --permanent`

- Test fetching the highscores  
    ` (echo "GET /scores?ctx=my-compo-2018";echo;echo;sleep 0.5 ) | nc osaka.jimu.net 8080`  
  - `GET /scores?ctx=mycompo-2018` is the URI to fetch scores associated with key "mycompo-2018"
  - `nc` is netcat, a telnet replacement
  - `echo;echo;` sends a couple blank lines to the server to let it know the HTML header has been sent and there is no POST data
  - `sleep 0.5` waits for half a second to give the server enough time to respond before we close the connection
  - `8080` is the port the server is listening on

- Better: curl http://osaka.jimu.net:8080/scores?ctx=my-compo-2018
- Post:  
    `curl http://osaka.jimu.net:8080/scores?ctx=my-compo-2018 -d '{"player":"Jim","score":99,"proof":"optional proof"}' --header "Content-Type: application/json"`
- Bugs:
  - Server.js: saveScore(scoreObj) should be `saveScore(score)`
  - index.js: var bodyParser = require('body-parser');
  - index.js: app.use( bodyParser.urlencoded({ extended: true }) );
  - Error: SQLITE_MISUSE: not an error
  - "optional proof" is surrounded by quotation marks for some reason:  
`try saveScore:   score={"error":"","value":{"context":1,"player":"Jim","value":99,"trust":0.5,"proof":"\"optional proof\""}}`

 schema:
CREATE TABLE `score` (`id` integer not null primary key autoincrement, `player` varchar(32) not null, `context` integer, `value` float not null, `trust` float null, `proof` undefined, `created_at` datetime not null default CURRENT_TIMESTAMP, `updated_at` datetime not null default CURRENT_TIMESTAMP, foreign key(`context`) references `context`(`id`));
CREATE INDEX `score_player_index` on `score` (`player`);


 | context | integer | json |
 |---------|---------|------|
 | id      | integer | no   |
 | player  | varchar(32) | * |
 | context | int     | no   |
 | value   | float   | no=score |
 | trust   | float   | none     |
 | proof   | undefined | "optional proof" |
 | created_at | datetime | no
 | updated_at | datetime | no
 | foreign key(context) | | no

