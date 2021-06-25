
Screenshotbot's webservice loads a file called `config.lisp` at start-up. You may use this file to configure additional plugins that are necessary, in particular for integrations with other external tools such as Slack or Jira.

You can reload `config.lisp` at any time without restarting the server and without downtime.

## Basic configuration

If `config.lisp` contains errors, you don't want it to leave the site in a bad stage. It's hard to do that as long as your file looks something like this:

```
(setf (installation) 
      (make-instance 'installation
                     :plugins (list ...)
                     :auth-providers (list ...)
                            
```

In this case, if the some code crashes the global state will remain unchanged.

