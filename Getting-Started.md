## Note
This Wiki was created using Ubuntu Server 16.04, and as such, some commands will be different on your machine.

This wiki assumes you have created a lamp stack to test your website, or at minimum a shared hosting account. If you already have a lamp stack, then let's get started on installing EC-Framework! If you already know how to install a framework like this (WordPress is another example), and already have put this on your server, head to step 4.

 1. First, we need to clone the repository.

`git clone https://github.com/elijahcruz12/EC-Framework.git`

 2. Now that we have it, we should rename it (Optional). This will make it easier to remember.

`mv EC-Framework/ hello-world/`

 3. The next step is to enter the directory.

`cd hello-world/`
OR
`cd EC-Framework/`

 4. Let's look at the directory structure.
```
hello-world/
--------- app/
          ------ config/
          ------ views/
                    ------ errors/
                    ------ pages/
                    ------ template/
--------- assets/
          ------ css/
          ------ js/
--------- system/
          ------ functions/
--------- .htaccess
--------- index.php
```

It's a lot to take in. Let's break it down.

* `app/`

In `app/`, we have 2 folders, `config/` and `views/` Let's look at them.

1. `config/` = The configuration details

In this folder, we have different files that can be used to change the variables of the site. For example, let's change the site's name.

Head to `app/config/static.php` and open it with your favorite text editor (or the command line, whichever you prefer.)

In the file we see a few variables. These variables are all labeled. Scroll down until you see the line that looks like this:

`$config["sitetitle"] = "EC-Framework";`

Change the site name to whatever you want. Save the file. Now let's view the site. You should notice that your sites top bar has changed, as in some other areas.