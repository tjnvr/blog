<!-- creation-date: 2026-08-22 -->
<!-- description: Une feuille de route actualisée de mon apprentissage du Java où je documente mon avancée et les ressources utilisées... -->
# Mon fil d'Ariane vers la maîtrise de Java

![Java](../../assets/images/Java.png){.small-centered}

Mon équipe originelle s'étant recomposée début 2025, je suis amené à travailler sur un périmètre additionnel dans ce nouvel idiome. Il m'incombe d'en saisir les nuances et la richesse afin de le manipuler avec finesse et précision. 

Ceci est mon fil d'Ariane pour m'y retrouver et documenter mon apprentissage. Les étapes listées ici ne sont pas nécessairement réalisée dans l'ordre [^1]

{{summary}}

## Feuille de route chronologique

_Liste mise à jour en fonction de l'avancement._

### Syntaxe et concepts théoriques introductifs

L'idée de cette étape est de suivre de la documentation afin de se familiariser avec les concepts et d'avoir à terme une vue générale de l'ensemble des APIs proposées par le langage. J'en profite pour manipuler via des [exercices](https://github.com/tjnvr/java-learning). Je me sers principalement de ces trois sites pour identifier la liste des sujets à creuser :

- [Oracle - The Java™ Tutorials](https://docs.oracle.com/javase/tutorial/)[^2]
- [Dev Java - General Tutorials](https://dev.java/learn/)
- [Baeldung - Get Started with Java](https://www.baeldung.com/get-started-with-java-series)

#### Liste des notions avec les ressources utilisées

- [x] [Object-Oriented Programming Concepts](https://docs.oracle.com/javase/tutorial/java/concepts/index.html)
- [x] [Language Basics](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/index.html)
- [x] [Classes and Objects](https://docs.oracle.com/javase/tutorial/java/javaOO/index.html)
- [x] [Annotations](https://docs.oracle.com/javase/tutorial/java/annotations/index.html)
- [x] [Interfaces and Inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/index.html)
- [x] [Numbers and Strings](https://docs.oracle.com/javase/tutorial/java/data/index.html)
- [x] [L'intro sur les Generics ](https://docs.oracle.com/javase/tutorial/java/generics/index.html) et la [section plus avancée](https://docs.oracle.com/javase/tutorial/extra/generics/index.html)
- [x] [Packages](https://docs.oracle.com/javase/tutorial/java/package/index.html) 
- [x] [Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)
- [x] [Basic I/O](https://docs.oracle.com/javase/tutorial/essential/io/index.html)
- [x] [Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/index.html)
- [ ] [Virtual Threads](https://dev.java/learn/api/virtual-threads/)
- [ ] Les CompletableFutures
  - [ ] [Java CompletableFuture Tutorial with Runnable Examples](https://www.callicoder.com/java-8-completablefuture-tutorial/)
  - [ ] [Guide To CompletableFuture](https://www.baeldung.com/java-completablefuture)
- [x] [The Platform Environment](https://docs.oracle.com/javase/tutorial/essential/environment/index.html)
- [ ] Collections and Streams
  - [x] [The Collections Framework](https://dev.java/learn/api/collections-and-streams/collections-framework/)
  - [ ] [The Stream API](https://dev.java/learn/api/collections-and-streams/streams/)
- [ ] [The Date Time API](https://dev.java/learn/api/date-time-regex/date-time/)
- [ ] [Reflection and Method Handles](https://dev.java/learn/api/reflection-method-handles/)
- [ ] [The Core JDK Tools](https://dev.java/learn/jvm/core-tools/)
- [ ] [JFR, Monitoring and Troubleshooting](https://dev.java/learn/jvm/monitoring-troubleshooting/)
- [ ] [JVM Memory Management and Garbage Collectors](https://dev.java/learn/jvm/tool/garbage-collection/)
- [ ] [Custom Networking](https://docs.oracle.com/javase/tutorial/networking/TOC.html)
- [ ] [JUnit User Guide](https://docs.junit.org/6.1.3/overview.html)
- [ ] [Apache Maven Tutorial](https://www.baeldung.com/maven)

### Approfondir la théorie

- [ ] Lire le livre [Effective Java](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/) pour écrire un code idiomatique et élégant.
![Java](../../assets/images/effective-java.jpg)
- [ ] Lire le livre [Head First Design Patterns](https://www.oreilly.com/library/view/head-first-design/9781492077992/) pour approfondir les paradigmes de la programmation orientée objets.
- [ ] Lire le livre [Optimizing Cloud Native Java: Practical Techniques for Improving Jvm Application Performance](https://www.oreilly.com/library/view/optimizing-cloud-native/9781098149338/) pour creuser ce qui se passe sous le capot.

### Pratiquer 

L'idée de cette partie est de réaliser un projet personnel abouti (architecture logicielle, testabilité, déploiement, performances) [^3].

[^1]: Un point à noter cependant est le fait que je n'utiliserai pas de LLMs pour m'aider à l'écriture du code pendant ce voyage. L'idée est de me confronter à la difficulté afin d'intégrer un maximum de choses. C'est en quelque sorte la constitution de ma capacité de réflexion relative à cet objet qui me permettra à l'avenir de mieux diriger et juger les verbiages des générateurs.
[^2]: Ce site tutoriel a vielli car il se base sur Java 8 (j'ai découvert a posteriori que [Dev Java](https://dev.java/) était le nouveau site de documentation pour les version supérieures à Java 8).
[^3]: Je suis parti sur l'implémentation d'un clone du `redis-server` comme sujet : https://github.com/tjnvr/toy-redis.
