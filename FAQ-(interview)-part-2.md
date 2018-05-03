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

# 18. Koji su glavni problemi _networking_-a?

# 19. Sta je to Garbage Collector?
<dl>
  <dd>The main purpose of garbage collection is to allow the programmer not to worry about memory management of the objects they create and use, though of course there's no avoiding it sometimes - it is always beneficial to have at least a rough idea of how garbage collection works.</dd>

  <dd>There are a few particular points of which to be aware.Two important ones from there:</dd>

  <dd> - Use delete statements. Whenever you create an object using a new statement, pair it with a delete statement. This ensures that all of the memory associated with the object, including its property name, is available for garbage collection. The delete statement is discussed more in “Freeing Objects.”</dd>

  <dd> - Use the var keyword. Any variable created without the var keyword is created at the global scope and is never eligible for garbage collection, presenting the opportunity for a memory leak.</dd>
  </dd>
</dl>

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

<dl>
  <dt></dt>
  <dd></dd>
</dl>