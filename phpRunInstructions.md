# Instructions to Run PHP Server from Terminal
### Steps to Run PHP Server LocalHost:
1. Navigate to the folder where your project is located.
2. Open a new terminal window in that location.
3. Type below comand to run the PHP server at localhost port 8080:
```
$ php -S 127.0.0.1:8080
```
4. In a new browser type:
http://127.0.0.1:8080 and hit Enter.
5. Apend "/yourFileName.php" to the visualize your PHP file.
6. To close the PHP server, in the terminal window, press **CTRL+C**

### Steps to Run PHP in using a Docker Container:
Video for references: https://www.youtube.com/watch?v=1Bg8dGnH524
1. Navigate to the folder where your project is located.
2. Open a new terminal window in that location or open your terminal in your IDE.
3. Type below comand to run the PHP Docker contairner server at localhost port 8080, that already defined in your docker-compose.yml file:
```
$ docker compose up --build
```
4. In a new browser type:
http://127.0.0.1:8080 and hit Enter.
5. Apend "/yourFileName.php" to the visualize your PHP file.
6. To close the PHP server, in the terminal window, press **CTRL+C**
7. To delete the PHP Container, in the terminal window, type:
```
$ docker compose down
```