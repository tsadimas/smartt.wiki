# How to read environment variables in PHP

1. add the variables in /etc/environment
2. add the /etc/environment in /etc/apache2/envvars (. /etc/environment)
3. use them in PHP (getenv('ENV_VAR_NAME'))