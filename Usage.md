Once the configuration is set. The next step is to generate a comma separated file containing your tasks. See an example below:

```
schoolwork,Genetics Problem Set,2019-12-10 12:20
schoolwork,Make presentation,2019-12-20 12:00
personal,work on rust program,2020-02-29 13:00
personal,wrap present for gf,2019-02-11 14:00
personal,memes,2019-10-02 22:00
```

The first value should be the tag that denotes the project. The second value should be the name of the task. The last field should be the date that the assignment is due in a `YYYY-MM-DD HH:MM` format. Tasks which are past their due date are ignored by the `rusty-krab-manager`.

Put the path to this file in your config file.