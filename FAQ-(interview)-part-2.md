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


# 21. SOLID:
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

# 22. DRY:
<dl>
  <dt>Dont Repeat Yourself</dt>
  <dd>In software engineering, don't repeat yourself (DRY) is a principle of software development aimed at reducing repetition of software patterns, replacing it with abstractions, or repetition of the same data, using data normalization to avoid redundancy.</dd>
</dl>

**References:**
[link1](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
[link1](https://www.codementor.io/joshuaaroke/dry-code-vs-wet-code-89xjwv11w)

# 23. KISS:
<dl>
  <dt>Keep It Simple, Stupid</dt>
  <dd>KISS is an acronym for "Keep it simple, stupid" as a design principle noted by the U.S. Navy in 1960. The KISS principle states that most systems work best if they are kept simple rather than made complicated; therefore simplicity should be a key goal in design and unnecessary complexity should be avoided.</dd>
</dl>

**References:**
[link1](https://softwareengineering.stackexchange.com/questions/178294/kiss-principle-applied-to-programming-language-design)
[link1](https://simpleprogrammer.com/kiss-one-best-practice-to-rule-them-all/)

# 21. SOLID:
<dl>
  <dt></dt>
  <dd></dd>
</dl>

**References:**
[link1](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)
