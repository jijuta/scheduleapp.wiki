## 설치
    $ git clone https://github.com/jijuta/scheduleapp.git
    $ npm install

## 데이터 베이스 설정 config/database.js
    module.exports = {
      host     : 'saesolsoft.co.kr',
      user     : 'dokjin2',
      password : '1234',
      port     : 3306,
      database : 'bnicorp'
    };

## 실행 확인
    npm start 또는  node index.js

    확인 http://localhost:3000 

## package.json

	{
	  "name": "scheduleapp",
	  "version": "0.0.1",
	  "description": "",
	  "main": "index.js",
	  "scripts": {
	     "test": "echo \"Error: no test specified\" && exit 1",
	     "start": "node index.js",
	     "watch": "nodemon index.js"
	  },
	  "dependencies": {
	    "body-parser": "^1.15.0",
	    "express": "4.14.0",
	    "mysql": "2.11.1"
	  }
	}
