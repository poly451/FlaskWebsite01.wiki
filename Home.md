Welcome to the FlaskWebsite01 wiki!

How To Serve Flask Applications with Gunicorn and Nginx on Ubuntu 14.04
https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04

Use systemd to Start a Linux Service at Boot
https://www.linode.com/docs/quick-answers/linux/start-service-at-boot/

How To Set Up Django with Postgres, Nginx, and Gunicorn on Ubuntu 18.04
https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04
The part that interests me is: Creating systemd Socket and Service Files for Gunicorn. Even this this is for Django, I'm hoping it's similar.

[Gunicorn as a Systemd service](https://bartsimons.me/gunicorn-as-a-systemd-service/)
* [Gunicorn & systemd & init & gunicorn.service](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-16-04) -- getting everything working.


[Nginx Documentation](https://nginx/docs/)
* (Nginx) Module ngx_http_core_module
https://nginx.org/en/docs/http/ngx_http_core_module.html#server
* (Nginx) Beginner’s Guide
https://nginx.org/en/docs/beginners_guide.html#proxy
* (Nginx) [Person with similar problem](https://stackoverflow.com/questions/42589781/django-nginx-emerg-open-etc-nginx-proxy-params-failed-2-no-such-file).

Misc
* [Find a bit of text inside a file](https://winaero.com/blog/find-files-containing-text-linux/). grep -iRl "text" ./
* This was the article that gave me the last piece of the puzzle: http://docs.gunicorn.org/en/latest/deploy.html