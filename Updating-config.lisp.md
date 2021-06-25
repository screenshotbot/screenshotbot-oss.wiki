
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

### A Quick overview of Lisp

In order to understand the above configuration it might be helpful to understand how Lisp translates to other non-Lisp languages. Roughly speaking:

* `(foo ...)` in Lisp is similar to `foo(...)` in most of other languages.
* `(setf x y)` translates roughly to `x = y`. 
* `(make-instance 'xyz ...)` translates to `new Xyz(...)`.
* Named arguments to functions and constructors are passed as `:arg-name arg-value`, similar to how you might do `foo(arg-name=arg-value)` in Python.

### For Lisp experts

All the code in the `config.lisp` file is loaded in the `screenshotbot/config` package that is defined here: https://github.com/screenshotbot/screenshotbot-oss/blob/main/src/screenshotbot/config.lisp#L7. Use this as guide for which symbols are available by default in the config file.

