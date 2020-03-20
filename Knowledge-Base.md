## Links


### Business Analysis

* [Domain Driven Design на практике](https://habr.com/ru/post/334126/)
* [Ubiquitous Language и Bounded Context в DDD](https://habr.com/ru/post/232881/)
* [Specification By Example – BDD для прагматиков](https://habr.com/ru/post/166747/)
* [Good example of documentation & domain analysis](https://github.com/kgrzybek/modular-monolith-with-ddd)
* [Business Process Model and Notation](https://en.wikipedia.org/wiki/Business_Process_Model_and_Notation)
* [Event Storming](https://buildplease.com/pages/fpc-2/)

### Architecture

* [CQRS](https://martinfowler.com/bliki/CQRS.html)
* [Проектирование программного обеспечения](https://habr.com/ru/post/74330/)

### Git

* [How to squash commits in git after they have been pushed?](https://stackoverflow.com/questions/5667884/how-to-squash-commits-in-git-after-they-have-been-pushed)
* [How do I squash two non-consecutive commits?](https://stackoverflow.com/questions/3921708/how-do-i-squash-two-non-consecutive-commits)

#### How to change location for images & containers of Docker?

Navigate to default location of Docker to configuration folder. On Windows it is

```
C:\ProgramData\Docker\config
```

open `daemon.json`. Add to this file 

```
  "data-root": "D:\\sdk\\docker"
```

