# 17. Navesti osnovne elemente web security-ja.
<dl>Like all competitive businesses, your application developers and operation teams are constantly under pressure to move quickly. Everybody wants their application security efforts to be effective, but only if they don’t unduly impede workflow or drive up costs. To balance these potentially-competing objectives, industry-leading organizations often use the following six elements in their approach to web application security.
  <dt>Active Sponsorship</dt>
  <dd>A visible, executive advocate or management sponsor is crucial to the success of any web application security initiative. Web application security requires ongoing collaboration among the involved teams: business leaders, IT leaders, development, operations, and security groups. Having demonstrable leadership backing makes it easier to put that collaboration in place and obtain necessary resources. </dd>
  <dt>Development Discipline</dt>
  <dd>Application security can’t be bolted on, it has to be baked into the development process and enforced at key milestones. Security should be explicitly considered when the technical requirements of the application are being defined, during coding, in the QA phase, and when applications are put into production.</dd>
  <dt>Developer Training</dt>
  <dd>There’s no way around it: secure coding is a skill unto itself that requires developer training. When developers, server admins, and others build and deploy applications, it’s essential that they be aware of where security flaws can come from. A recent study by the Ponemon Institute found that more than half of the developers questioned had no formal training in application security. Making applications resilient to attack is tough if you 
don’t know what to look for, even if you’re equipped with the right tools (which most organizations still are not).</dd>
  <dt>Threat Modeling</dt>
  <dd>Before you can protect your applications, data and other IT assets, you have to understand the fundamentals behind a potential attack. In particular, it’s critical think about who might have the motive, opportunity, 
and means to attack.</dd>
  <dt>Automated Testing</dt>
  <dd>While a great many problems can be avoided by focusing on security during development, some vulnerabilities will inevitably sneak in. This is where having the right application security tools and technology makes a huge difference.</dd>
  <dt>Attack Blocking</dt>
  <dd>In the ideal world, applications would always be perfectly secure; realistically, bugs happen and vulnerabilities inevitably appear. But fixing and deploying changes to applications takes time—when it can be done at all. </dd>
</dl>

**References:**
[link1](https://www.qualys.com/forms/whitepapers/six-essential-elements-web-application-security/)


# 18. Koji su glavni problemi _networking_-a?

A network is defined as a group (2 or more) of systems such as Windows desktop and server platforms that connect together for the purpose of sharing resources. Typical resources include printers, storage devices and folders that include files and other data that users may wish to use. Networks are used to give centralized access (secure access) to networked resources and generally, the entire network (whether it be a home based office, or a corporation’s infrastructure) all connect up to the biggest shared resource in use today – the World Wide Web. Tie all of these dissimilar systems and resources together and you can start to see why so many people have issues connecting to, staying connected to or just plain ‘setting up’ their networks. 
<dl>
  <dt>Initial Configuration</dt>
  <dd>The first problem that comes to mind is glitches that occur when configuring your network, your systems and resources for use. There are many components to a typical network and as size and use grows, so do its complexities and the possibility for problems to arise. </dd>
  <dt>Credential, Permission and Rights Problems </dt>
  <dd>So, if you configured everything correctly and connected all systems without issue – then what could possibly go wrong? The first problem that comes to mind with Windows systems is credentials, permissions and rights. Most times, you may try to access a host and not be able to because… yep, you guessed it – because they can not log in, or they do not have permissions to access resources once they are logged in. </dd>
  <dt>Network Performance </dt>
  <dd>This is by far the most common issue with networking in general. With Windows, performance can be affected in many ways. For example, if you build or buy a computer system without taking into consideration the applications you will run across the network.</dd>
  <dt>TCP/IP and other Protocol Problems</dt>
  <dd>There are many reasons why this can be an issue, to name a few – ISP-based protocol issues, DHCP, APIPA, DNS, IP addressing and/or using a different protocol suite other than TCP/IP within your network. You can solve most of your TCP/IP related problems by having an updated document of your topology, even if it is a few systems. </dd>
  <dt>General Security Concerns</dt>
  <dd>The #1 networking issue when dealing with Windows clients is the poor application of basic security services and features - or lack thereof. For example, your system may get a virus (or other type of Malware) that causes the network to fail… or, ties up your systems resources so intensely that you cannot even browse a Web page. </dd>
</dl>

**References:**
[link1](http://techgenix.com/top-5-networking-issues-windows-clients/)

# 19. Sta je to Garbage Collector?
<dl>
  <dd>The main purpose of garbage collection is to allow the programmer not to worry about memory management of the objects they create and use, though of course there's no avoiding it sometimes - it is always beneficial to have at least a rough idea of how garbage collection works.</dd>

  <dd>There are a few particular points of which to be aware.Two important ones from there:</dd>

  <dd> - Use delete statements. Whenever you create an object using a new statement, pair it with a delete statement. This ensures that all of the memory associated with the object, including its property name, is available for garbage collection. The delete statement is discussed more in “Freeing Objects.”</dd>

  <dd> - Use the var keyword. Any variable created without the var keyword is created at the global scope and is never eligible for garbage collection, presenting the opportunity for a memory leak.</dd>
  </dd>
</dl>

**References:**
[link1](https://codeburst.io/javascript-pass-by-value-and-pass-by-reference-in-javascript-fcf10305aa9c)

# 20. Koja je razlika izmedju "Pass by Value" i "Pass by Reference"?
<dl>
  <dt>Pass by Value</dt>
  <dd>In Pass by Value, Function is called by directly passing the value of the variable as the argument. Changing the argument inside the function doesn’t affect the variable passed from outside the function.

Javascript always pass by value so changing the value of the variable never changes the underlying primitive (String or number).

**However**, when a variable refers to an object which includes array, the value is the reference to the object.</dd>

  <dt>Pass by Reference</dt>
  <dd>In Pass by Reference, Function is called by directly passing the reference/address of the variable as the argument. Changing the argument inside the function affect the variable passed from outside the function. In Javascript objects and arrays follows pass by reference.
</dd>
</dl>

**References:**
[link1](https://codeburst.io/javascript-pass-by-value-and-pass-by-reference-in-javascript-fcf10305aa9c)

# 21. Koja je razlika izmedju interpretera i kompajlera:
<dl>
  <dt>Kompajler</dt>
  <dd>Računar neposredno razume samo mašinski jezik. Program, u ma kojem drugom programskom jeziku, za računar je obični tekst koji mu ne znači apsolutno ništa. Stoga se programi pisani u drugim programskim jezicima moraju prevesti u mašinski jezik uz pomoć posebnih programa prevodilaca koji se nazivaju kompajleri.</dd>
<dd>Program napisan u nekom višem programskom jeziku (pre prevođenja) naziva se izvorni program (ili izvorni kod).</dd>
  <dt>Interpreter</dt>
  <dd>Pored kompajlera, postoji i drugi tip programa prevodilaca: to su interpreteri. Za razliku od kompajlera, kod kojih se prvo čitav izvorni program prevodi u mašinski jezik pa tek tada započinje njegovo izvršavanje, interpreteri uzimaju jednu naredbu izvornog programa, prevode je, izvršavaju je, "zaboravljaju" njen prevod, uzimaju sledeću naredbu, prevode je, izvršavaju, itd.</dd>
  <dd>Radi poredjenja, moze se reci da interpreteri podsećaju na čoveka – prevodioca koji obavlja simultano prevođenje nekog govora sa jednog jezika na drugi, uporedo dok govornik govori. S druge strane, kompajleri podsećaju na čoveka – prevodioca koji dobije pisani tekst na jednom jeziku, a predaje kao rezultat svoga rada pisani tekst na drugom jeziku.</dd>
</dl>

**References:**
[link1](https://www.scribd.com/doc/56472501/Kompajleri-i-interpreteri)


# 22. SOLID:
In object-oriented computer programming, the term SOLID is a mnemonic acronym for five design principles intended to make software designs more understandable, flexible and maintainable. The principles are a subset of many principles promoted by Robert C. Martin. Though they apply to any object-oriented design, the SOLID principles can also form a core philosophy for methodologies such as agile development or adaptive software development. The SOLID acronym was introduced by Michael Feathers.
<dl>
  <dt>Single responsibility principle</dt>
  <dd>a class should have only a single responsibility (i.e. changes to only one part of the software's specification should be able to affect the specification of the class).</dd>
  <dt>Open/closed principle</dt>
  <dd>"software entities … should be open for extension, but closed for modification."</dd>
  <dt>Liskov substitution principle</dt>
  <dd>"objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program."</dd>
  <dt>Interface segregation principle</dt>
  <dd>"many client-specific interfaces are better than one general-purpose interface.</dd>
  <dt>Dependency inversion principle</dt>
  <dd>one should "depend upon abstractions, [not] concretions.</dd>
</dl>

**References:**
[link1](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design))
[link2](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design)

# 23. DRY:
<dl>
  <dt>Dont Repeat Yourself</dt>
  <dd>In software engineering, don't repeat yourself (DRY) is a principle of software development aimed at reducing repetition of software patterns, replacing it with abstractions, or repetition of the same data, using data normalization to avoid redundancy.</dd>
</dl>

**References:**
[link1](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
[link1](https://www.codementor.io/joshuaaroke/dry-code-vs-wet-code-89xjwv11w)

# 24. KISS:
<dl>
  <dt>Keep It Simple, Stupid</dt>
  <dd>KISS is an acronym for "Keep it simple, stupid" as a design principle noted by the U.S. Navy in 1960. The KISS principle states that most systems work best if they are kept simple rather than made complicated; therefore simplicity should be a key goal in design and unnecessary complexity should be avoided.</dd>
</dl>

**References:**
[link1](https://softwareengineering.stackexchange.com/questions/178294/kiss-principle-applied-to-programming-language-design)
[link1](https://simpleprogrammer.com/kiss-one-best-practice-to-rule-them-all/)


# 25. Programske paradigme:
Programming paradigms are a way to classify programming languages based on their features. Languages can be classified into multiple paradigms.
<dl>
  <dt>Procedural programming</dt>
  <dd>Procedural programming, derived from structured programming, based upon the concept of the procedure call. Procedures, also known as routines, subroutines, or functions, simply contain a series of computational steps to be carried out.</dd>
  <dt>Object-oriented programming (OOP)</dt>
  <dd>Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which may contain data, in the form of fields, often known as attributes; and code, in the form of procedures, often known as methods. A feature of objects is that an object's procedures can access and often modify the data fields of the object with which they are associated (objects have a notion of "this" or "self"). </dd>
  <dt>Functional programming</dt>
  <dd>In computer science, functional programming is a programming paradigm—a style of building the structure and elements of computer programs—that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data. It is a declarative programming paradigm, which means programming is done with expressions[1] or declarations[2] instead of statements. </dd>
  <dt>Declarative programming </dt>
  <dd>declarative programming is a programming paradigm—a style of building the structure and elements of computer programs—that expresses the logic of a computation without describing its control flow</dd>
</dl>

**References:**
[link1](https://en.wikipedia.org/wiki/Comparison_of_programming_paradigms)

# 26. Abstract class vs Interface
<dl>
  <dt>Interfaces</dt>
  <dd>An interface is a contract: The guy writing the interface says, "hey, I accept things looking that way", and the guy using the interface says "OK, the class I write looks that way".
An interface is an empty shell. There are only the signatures of the methods, which implies that the methods do not have a body. The interface can't do anything. It's just a pattern.
Implementing an interface consumes very little CPU, because it's not a class, just a bunch of names, and therefore there isn't any expensive look-up to do. It's great when it matters, such as in embedded devices.</dd>
  <dt>Abstract classes</dt>
  <dd>Abstract classes, unlike interfaces, are classes. They are more expensive to use, because there is a look-up to do when you inherit from them.
Abstract classes look a lot like interfaces, but they have something more: You can define a behavior for them. It's more about a guy saying, "these classes should look like that, and they have that in common, so fill in the blanks!".</dd>
</dl>

**References:**
[link1](https://stackoverflow.com/questions/1913098/what-is-the-difference-between-an-interface-and-abstract-class?rq=1)

# 27. Virtual method:
<dl>
  <dt></dt>
  <dd>In object-oriented programming, in languages such as C++, and Object Pascal, a virtual function or virtual method is an inheritable and overridable function or method for which dynamic dispatch is facilitated. This concept is an important part of the (runtime) polymorphism portion of object-oriented programming (OOP). In short, a virtual function defines a target function to be executed, but the target might not be known at compile time.</dd>
</dl>

**References:**
[link1](https://en.wikipedia.org/wiki/Virtual_function)

# 28. Static method vs Instance method:
<dl>
  <dt></dt>
  <dd>Instance method are methods which require an object of its class to be created before it can be called. ... Instance or non static methods are invoked by using object reference. Static methods can't access instance methods and instance variables directly.</dd>
</dl>

**References:**
[link1](https://stackoverflow.com/questions/11993077/difference-between-static-methods-and-instance-methods)

# 29. Method overload vs override:
<dl>
  <dt>Overloading :(same function name but different signature)</dt>
  <dd>
1. Two or more methods having the same name with different arugment in same class is known as Overloading.

2. Overloading is used when you want to extend the functionlity.

3. Overloading is known as compile time polymorphism</dd>
  <dt>Overriding :(same function name but same signature)</dt>

  <dd>

1. Two or more methods having the same method name and same arugment in parent class and child class in known as overriding.

2. Overriding is used when you want to reuse the existing functionlity.

3. Overriding is known as run time polymorphism</dd>
</dl>

**References:**
[link1](https://www.youth4work.com/Talent/Core-Java/Forum/117848-overloading-and-overriding)

# 30. Design patterns (Singleton, Factory, Decorator):
<dl>
  <dt>Singleton</dt>
  <dd>Singleton pattern is one of the simplest design patterns. This type of design pattern comes under creational pattern as this pattern provides one of the best ways to create an object.

This pattern involves a single class which is responsible to create an object while making sure that only single object gets created. This class provides a way to access its only object which can be accessed directly without need to instantiate the object of the class.</dd>
  <dt>Factory</dt>
  <dd>Factory pattern is one of the most used design patterns in Java. This type of design pattern comes under creational pattern as this pattern provides one of the best ways to create an object.

In Factory pattern, we create object without exposing the creation logic to the client and refer to newly created object using a common interface.</dd>
  <dt>Decorator</dt>
  <dd>Decorator pattern allows a user to add new functionality to an existing object without altering its structure. This type of design pattern comes under structural pattern as this pattern acts as a wrapper to existing class.

This pattern creates a decorator class which wraps the original class and provides additional functionality keeping class methods signature intact.</dd>
</dl>

**References:**
[link1](https://www.tutorialspoint.com/design_pattern/factory_pattern.htm)

# 31. Sta je "unit testing":
<dl>
  <dt></dt>
  <dd>In computer programming, unit testing is a software testing method by which individual units of source code, sets of one or more computer program modules together with associated control data, usage procedures, and operating procedures, are tested to determine whether they are fit for use
Unit testing is commonly automated, but may still be performed manually. The IEEE does not favor one over the other.[6] The objective in unit testing is to isolate a unit and validate its correctness. A manual approach to unit testing may employ a step-by-step instructional document. However, automation is efficient for achieving this, and enables the many benefits listed in this article. Conversely, if not planned carefully, a careless manual unit test case may execute as an integration test case that involves many software components, and thus preclude the achievement of most if not all of the goals established for unit testing.</dd>
</dl>

**References:**
[link1](https://en.wikipedia.org/wiki/Unit_testing)

# 32. Sta je to Continuous Integration / Continuous Delivery? Kako se `unit testing` uklapa u CI/CD?:
<dl>
  <dt>Continuous Integration</dt>
  <dd>Continuous Integration (CI) is the process of automating the build and testing of code every time a team member commits changes to version control. CI encourages developers to share their code and unit tests by merging their changes into a shared version control repository after every small task completion. Committing code triggers an automated build system to grab the latest code from the shared repository and to build, test, and validate the full master branch (also known as the trunk or main).

CI emerged as a best practice because software developers often work in isolation, and then they need to integrate their changes with the rest of the team’s code base. Waiting days or weeks to integrate code creates many merge conflicts, hard to fix bugs, diverging code strategies, and duplicated efforts. CI requires the development team’s code be merged to a shared version control branch continuously to avoid these problems.</dd>
  <dt>Continuous Delivery</dt>
  <dd>Continuous Delivery is the ability to get changes of all types—including new features, configuration changes, bug fixes and experiments—into production, or into the hands of users, safely and quickly in a sustainable way.

The goal is to make deployments—whether of a large-scale distributed system, a complex production environment, an embedded system, or an app—predictable, routine affairs that can be performed on demand.

We achieve all this by ensuring our code is always in a deployable state, even in the face of teams of thousands of developers making changes on a daily basis. We thus completely eliminate the integration, testing and hardening phases that traditionally followed “dev complete”, as well as code freezes.</dd>
  <dt>Continuous Testing</dt>
  <dd>The key to building quality into our software is making sure we can get fast feedback on the impact of changes. Traditionally, extensive use was made of manual inspection of code changes and manual testing (testers following documentation describing the steps required to test the various functions of the system) in order to demonstrate the correctness of the system. This type of testing was normally done in a phase following “dev complete”. However this strategy have several drawbacks:

Manual regression testing takes a long time and is relatively expensive to perform, creating a bottleneck that prevents us releasing software more frequently, and getting feedback to developers weeks (and sometimes months) after they wrote the code being tested.

Manual tests and inspections are not very reliable, since people are notoriously poor at performing repetitive tasks such as regression testing manually, and it is extremely hard to predict the impact of a set of changes on a complex software system through inspection.

When systems are evolving over time, as is the case in modern software products and services, we have to spend considerable effort updating test documentation to keep it up-to-date.

In order to build quality in to software, we need to adopt a different approach. Our goal is to run many different types of tests—both manual and automated—continually throughout the delivery process.</dd>
</dl>

**References:**
[link1](https://docs.microsoft.com/en-us/azure/devops/what-is-continuous-integration)
[link2](https://continuousdelivery.com/)
[link3](https://continuousdelivery.com/foundations/test-automation/)

