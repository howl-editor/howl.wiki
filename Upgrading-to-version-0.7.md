*WIP*

The major backwards incompatible change in upgrading to 0.7 is [[The Command Interaction Refactor]].

## The `command` module

Commands handlers now accept a single argument only. Some commands that accepted multiple commands have been switched to accept a table with fields instead. For instance:

```moonscript
-- 0.6 exec accepts two arguments
howl.command.exec '/tmp', 'ls'

-- 0.7 exec needs cmd and working_directory fields
howl.command.exec cmd: 'ls', working_directory: '/tmp'
```


## The `interact` module

Behaviour of pre-defined interactions may have changed. Some similarities and differences are shown below:

### read_text

This should work the same.

```moonscript
-- works in both 0.6 and 0.7
howl.interact.read_text
  prompt: 'Name:'
  title: 'Enter your name'
```

### select

The `select` has fewer features. It does not accept `hide_until_tab`, `allow_new_value` or the `on_change` callback. For using something like `on_change` or `allow_new_value` you have to switch to the newer `explore` interaction (see the [API](https://howl.io/doc/api/interact.html) and implement it yourself. The call remains identical but returns different values. In 0.6 this returned a table with `selection` and `text` keys where text was the user entered text. In 0.7 only the selection value is returned.

```moonscript
-- select call works in both 0.6 and 0.7, but returns different values
howl.interact.select
  prompt: 'Ice cream choice:'
  items: {'vanilla', 'chocolate'}

-- in 0.6 this returns 
   {selection: 'vanilla', text: ''}
-- in 0.7 this returns 
   'vanilla'
```


