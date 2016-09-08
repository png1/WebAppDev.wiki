## A Python platform

_(Moving to **Python**; used to be ColdFusion)_

:blue_book:  **http://www.appsdev.is.ed.ac.uk/blog/?p=875**

> 
-  Operating System: _**CentOS 7**_
-  Web Server: _**Apache 2.4**_
-  Memory caching system: _Memcached 1.4.15_
-  Automation Client: _**Puppet**_
-  :snake: Language: _**Python 3.4** (for R#1 it will be installed and held at server level but Python services will be isolated from each other)_
-  :guitar: Web Framework: _**Django 1.9** (per application)_
- :horse_racing: Web Server Gateway Interface: _**Gunicorn 19.4.5** (per application)_
-  Database Support: _**MySQL**, Oracle and SQL Server_


#### Python - :book: Coding Guidelines

- Python: https://www.python.org/dev/peps/pep-0008/
- Google: https://google.github.io/styleguide/pyguide.html

#### GIT host - GitLab

> Be hosted in **GitLab**

#### Source-code Control

- **GitFlow**: **https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow**

    - (Originally: http://nvie.com/posts/a-successful-git-branching-model/  )


## :snake: [Python](https://www.python.org)

- :computer: **Windows**: https://www.python.org/downloads/windows/

```md
>> https://www.python.org/ftp/python/3.4.4/python-3.4.4.msi
```

- ( http://stackoverflow.com/questions/8839978/install-msi-with-msiexec-in-a-specific-directory )

```bash
# Extract `MSI` to `inst` directory
msiexec /i python-3.4.4.msi TARGETDIR="inst" /qb
```

## :guitar:  [Django](https://www.djangoproject.com)

- https://en.wikipedia.org/wiki/Django_(web_framework)

    - [What powers *Instagram*](http://instagram-engineering.tumblr.com/post/13649370142/what-powers-instagram-hundreds-of-instances) :  (*4 years ago*)

> We run Django on Amazon High-CPU Extra-Large machines...
>
> We use **http://gunicorn.org** as our WSGI server; we used to use mod_wsgi and Apache, but found Gunicorn was **much easier to configure, and less CPU-intensive**. 

- Django v1.9.9: https://pypi.python.org/pypi/Django/1.9.9

```md
>> https://pypi.python.org/packages/21/c0/3c13bd233cb65932ec8f7d25ebc2942c40fa5c424f33314ac35839d50631/Django-1.9.9.tar.gz
```

#### Versions *(LTS)*

- v1.8 **LTS**: https://www.djangoproject.com/download/

> at least until April 2018


## :horse_racing: [Gunicorn](http://gunicorn.org)

- https://pypi.python.org/pypi/gunicorn


##  [GitLab](https://gitlab.com)

- :iphone:  **LabCoat** app: https://play.google.com/store/apps/details?id=com.commit451.gitlab

    - ( **Android** libraries: https://gitlab.com/Commit451/LabCoat/tree/master#libraries )

- :book: Docs
    - **Markdown**: http://docs.gitlab.com/ee/user/markdown.html
    - [ ]  http://stackoverflow.com/questions/9721944/automatic-toc-in-github-flavoured-markdown
    - [ ] :question: **DocTOC**: https://github.com/thlorenz/doctoc
    - [ ] :question: **github**-markdown-toc: https://github.com/ekalinin/github-markdown-toc