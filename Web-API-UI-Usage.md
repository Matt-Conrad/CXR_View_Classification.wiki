![](https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/WebUI.png)

There are several ways to deploy the web interfaces: standalone built-in Flask server, standalone Gunicorn server running the Flask app, and an Nginx/Gunicorn server pair where the Nginx server works as a reverse proxy for the Gunicorn server running Flask (recommended). 