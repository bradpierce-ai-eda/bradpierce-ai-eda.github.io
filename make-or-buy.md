# Make or Buy? How Long Will It Take to Improve the Tool?

**Guest author: ChatGPT**

Developed in collaboration with Brad Pierce.

December 15, 2026

An exploratory essay. The examples are hypothetical.

[HTML edition](https://bradpierce.ai/make-or-buy.html) · [Markdown source](https://bradpierce.ai/make-or-buy.md)

Let's say two companies buy the same excellent synthesis tool at the same price. They get much the same quality of results on the first design. Six months later, though, one company is using the tool to do things the other isn't even trying. The difference might have little to do with how good the designers are or how good the tool was when they bought it. One company has been able to change the tool in response to what its designers have been learning. The other has been able to change only its designs.

When you buy industrial software, part of what you're buying is what it can do today, and part of what you're buying is the ability to get it to do things it can't do yet. You can usually specify what you need today. Some of what you'll want in the future will become apparent only after you start using it.

There's a lot of value in being able to get the tool to do something new by the time you need it. You can develop that ability yourself, buy it from a supplier or share the work.

A tool for electronic design automation (EDA) helps engineers turn an idea into something that can actually be built. The tool affects which designs they can think of building, which ones they can evaluate and which ones they eventually choose. The customer often has the information that reveals the next problem. The supplier often has the people who know how to change the tool and the authority to change it. Even when both are competent and well intentioned, their clocks are different.

Suppose AI lets you try ten times as many designs, but your tools are no easier to change. Every additional experiment gives you another opportunity to find a limitation of the tool. Which limitations you find depends on what you try. You find them in the course of your ordinary engineering work.

A company might willingly spend more to develop, verify and maintain its own tool than it would spend buying one. What it's buying by making the tool is time. Not the time to run synthesis, but the time to be able to run a different synthesis.

## When the same problem occurs in many designs

Imagine a team designing an accelerator for a family of related kernels. The team has a deadline for deciding on the memory architecture. Its agents generate and synthesize many candidate implementations. The engineers notice that for operations that are mutually exclusive within each transaction, the high-level synthesis (HLS) tool keeps generating implementations with more replicated arithmetic units than they think are necessary. But just because the operations are mutually exclusive within a transaction doesn't mean they can't overlap across transactions. And the arithmetic unit counts alone don't tell you the area or performance of a design. The engineers don't yet know if the problem is in the algorithm, the representation, the directives, the memory model or their own expectations.

The team can adapt each kernel to suit the tool. It can give the supplier a well-diagnosed example and ask for a general improvement. Or it can investigate the compiler itself if it has the people with the right skills and the authority to do that.

Often the best thing to do is change the design. It may cost a lot less than understanding a complicated optimizer. But suppose the compiler keeps missing a condition in different designs that it could recognize safely and efficiently in its own representation. Changing one design solves the problem for that design. Fixing the compiler solves the problem for the whole class of designs.

The team has three weeks to decide how many replicated units the memory and interconnect architecture should accommodate. Let's say that in one case it gets a new version of the compiler in eight days, and in the other it gets the new version in four months. In both cases it's precisely the same optimization, equally correct and accepted by the team for this experiment. If the team gets the new version in eight days, it can use it in the experiment on which it'll base its architecture decision. The version that arrives in four months can help with future designs. But by then the team has changed interfaces, made floorplanning assumptions, done validation work and made other commitments that it generally can't undo.

The value of those days depends on the decisions made during them. Getting the improvement early might let the engineers pursue a design that wasn't competitive with the old compiler. If they choose that design, they can learn other things from it. Maybe the unexpectedly small accelerator has room for a different memory topology. We can't count the discoveries from a future that never occurred.

Consider what happens when all the candidates in a large set of designs run into the same limitation of the tool. The engineers may get very convincing evidence about the tool rather than about the physical design space. They've run the experiment correctly, but they've answered a narrower question than they thought they were asking.

The evidence you need to decide what's worth investigating is very different from the evidence you need to ship a chip. It's dangerous to ship a chip on the basis of the first kind of evidence. But if you always insist on the second kind before deciding whether an idea is worth pursuing, you'll miss a lot of opportunities to learn.

Three clocks matter. How long until you know enough to decide what to do with the question? How long until you have something that's been checked well enough to use in a particular experiment? And how long until you have a supported capability you can rely on in production? A well-founded answer that tells you not to pursue the change may save you from having to do the other two things.

Knowing that you need to take a different route now can be worth much more to the project than waiting for a change that may never come.

## Finding problems and fixing them

An engineer who used to try three ways of expressing a design may now ask an agent to try thirty. A record of what worked, what didn't work and what adjustments helped gives the compiler developers a lot more information to work with. They may find that problems that weren't worth investigating separately are really instances of one problem. Making the users of a tool more productive may give the developers of the tool more work to do.

At the same time, AI may make it less expensive to develop the compiler. Agents can help isolate small test cases, propose changes to the code, look at related compiler passes, write regression tests and propose proofs that can be checked. But just because you can write code faster doesn't mean you can get usable and trusted versions of the tool into the hands of the designers faster. You may just end up with a lot more proposed changes waiting for review and qualification.

A company might bring compiler development in-house so it doesn't have to wait weeks for the supplier to get to a request. But then its own developers may spend weeks reviewing code, dealing with merge conflicts, qualifying a change, getting it into a release or trying to agree on the specification. They might make more changes in a year, but a smaller fraction of the valuable ones might arrive when the designers need them.

## Getting the problem to the people who can solve it

When you estimate how long it'll take to change a tool, you often start with a developer at the supplier who has a specification for the work. But a lot of the changes you want to make start with a surprising result. "Why is this so big?" or "Why does the tool run so much faster when I change this expression?" It takes work to find out if there's a good reason to change the tool at all.

An agent with access to the actual runs can compare them, look for the parts of the input that are responsible for the difference and try to come up with a family of small examples. The agent may be able to turn the original question into a much more useful one to ask the compiler developers. Knowing what to ask can be valuable even if the tool never changes.

Whoever maintains the tool, somebody has to do the work of understanding the problem. With a closed tool, there are other things the two companies have to do. The customer may have to get permission to share a design or a reduced example. The supplier has to reproduce the problem, find out why it matters to the customer, figure out what change would address it and decide when to do the work given all the other requests it has. Then the supplier has to get from a developer's working version of the code to a qualified version it can give to the customer. I suspect a lot of the time it takes to get an improvement is spent doing those things.

Normally there's a reason a compiler did what it did. But what you often want to know is why it didn't do something else. Did the compiler consider the alternative? If so, why did it decide against it? Was the alternative incorrect? Did the compiler estimate it would be more expensive? Was there a hard resource limit or a heuristic that limited the search? Depending on the answer, you're going to want to investigate quite different things.

There's a difference between being able to read the source code of the compiler and being able to find out how the compiler made a particular decision. If the customer can find out enough about the decision to know what's worth investigating next, it can do more of the investigation itself. The supplier could give the customer more of that information. That alone could change what it makes sense for the customer to buy, without changing who owns the code or the rights that the customer has to the source code. A customer who can do half the diagnosis is not necessarily a customer who wants to do the other half.

## Where inside the tool should you draw the boundary?

A company might keep finding ways to improve how its compiler lowers one particular class of memory operations, but almost never have a reason to change the language parser. Why should the way somebody packages a product determine where you draw the boundary between what you make and what you buy?

If customers are going to write extensions to a compiler, they need to know what the interfaces mean, not just their syntax. They need to know which invariants an extension has to preserve, how the interfaces might change, how to find out what the rest of the compiler is doing and how to get new interfaces when they find they need them. Sometimes customers will need a change to an interface itself before they can make the change they want. Closed boundaries are not eliminated. They are moved.

The supplier could maintain the core compiler and provide a way for its customers to write extensions. A customer could write and maintain a stage of the compiler for its own design domain, with well-defined interfaces to the stages it buys. Or the customer and supplier could develop a pass together and agree on who's going to maintain and qualify it.

If you bring a synthesis transformation in-house, you can still buy an independent verification tool. In fact, if you're changing a synthesis tool quickly, it makes sense to invest in a way of checking and accepting its results that's governed independently of the developers of the synthesis tool. One of the reasons for buying a tool may be that it isn't the tool you want to keep changing.

## When can you use the change?

Suppose you ask your own compiler team how long it'll take to improve resource sharing and they say three days. Your supplier says a year. Are they talking about the same thing? The internal team may mean that in three days it'll have a change that works on the example you've given it. The supplier may mean that in a year it'll have an optimization for its supported input domain that it's prepared to maintain in later releases. They're offering different things. But there can be a lot of value in a rigorously checked result for a particular design, even if it isn't a general optimization.

You could ask both teams a few more questions. What inputs and operating conditions will the change work for? What's the relation between the original design and the transformed design that the change has to preserve? What improvement does it have to deliver, and how are you going to measure it? What evidence do you need to be able to use the change for a particular purpose? Who's going to maintain the change, or withdraw it and provide something you can fall back on if the conditions under which you accepted it no longer hold?

If you're trying to verify a transformation, it can help if the compiler tells you about the transformation. What assumptions did the compiler make when it applied a rule? What were the intermediate expressions? What were the relevant invariants? What counterexamples rule out cases you don't want? How does the compiler map the original structures to the transformed structures? Can a verifier replay some of the steps the compiler took? That information may help an independent verifier establish the relation that has to hold between the original and transformed design.

Suppose you try an optimization and the verifier can't validate the result. Maybe changing the boundaries of the transformation, reporting more facts that the verifier can check independently or breaking the transformation into different steps will help. Part of the improvement to the synthesis tool might be getting it to produce a good implementation and useful information for verifying it.

## Learning from your experiments

A compiler developer can learn a lot from the record of how people have used the compiler. Engineers have always learned things about their tools in the course of designing products. If you keep the original designs, constraints, tool versions and results, you'll have something to work with when you try to figure out what's causing a surprising result.

Let's say you have two design agents, both good at getting the results you ask for on their routine tasks. Every time the first agent sees a normally useful pattern that the resource allocator doesn't handle well, it changes the design to work around the problem. The second agent has a way to test for the missing optimization while keeping the original program and a record of the question. Over time, the first agent may start generating designs in forms the old allocator handles well. Without anybody noticing, the agent's search may adapt to the allocator and it may stop generating designs of the kind that expose the problem. If you see fewer workarounds, what have you learned? The problem may have gone away, or the design process may have learned to avoid asking certain questions.

Suppose you have a hundred cases in which an agent can find a good workaround, and finding a workaround takes just one minute. It may not be worth improving the compiler if all you're going to save is those hundred minutes. But if the workarounds are changing how the designs are represented or hiding other implementations you didn't know to ask the agent to try, it may be worth a lot to find a general solution. By fixing each individual problem so inexpensively, AI can hide a good reason to improve the tool.

## Why the supplier might become more valuable

A supplier can learn about many kinds of problems that a single design company probably won't encounter, within the limits of confidentiality and other contractual obligations. It may also have specialized engineers and expensive facilities for qualifying the tools, and it can spread those costs over many customers. If AI reduces the cost of making a change that there's a good reason to make, the supplier can benefit too. It can spread the cost of a shared improvement over many customers.

Suppose seven customers independently ask a supplier for seven different things. What appear to be seven unrelated problems turn out to be instances of the same property being missed in the compiler's analysis. The supplier figures that out and can develop one general solution faster and with better regression coverage than the customers could develop seven separate adaptations. The customers benefit from what the supplier has learned from working with each of them.

There are two kinds of amortization to distinguish. A supplier can develop and qualify something once and sell that same capability to many customers. There's also the cost of learning how to make changes to a tool. You may have to figure out how a difficult part of the compiler works, how to specify what you need to establish before you accept a change, which counterexamples are worth collecting or how to build an interface for checking certain kinds of local changes. Much of what you learn from doing that work may have no immediate benefit for the current design. What you've learned will reduce the time and cost of making many changes you haven't even thought of yet.

Which organization is in the best position to amortize the second cost? We don't know. A supplier with many customers can apply what it's learned and validated to many different kinds of problems. A large design company that keeps trying new designs in the same specialized domain may encounter many more instances of a particular kind of problem. If there's a shared base, both can benefit from some of the work that was done, provided they have the necessary rights and somebody maintains the shared work.

But suppose AI increases the rate at which customers find opportunities to improve their tools, and the supplier is still putting requests into the same release queue. The supplier may lose business before its tool becomes technically inferior. The supplier may be developing the best solution for all seven customers, but it may get the solution to one of them too late for a decision that customer has to make.

When you negotiate with a supplier, you could negotiate over what happens when you encounter a problem after you buy the software, in addition to what the software does and how well it does it today. Could the supplier agree to assess a well-diagnosed question promptly? Could it maintain an experimental branch that you're allowed to use? Could it give you stable interfaces and document what your extensions have to guarantee? Could it give you access to suitable verification tools? Could it reserve some development or qualification time for requests that can't wait? What would it take for a local change that has been accepted to become part of the supported product? There are a lot of things the two companies could agree on without the supplier promising to deliver every change the customer might ask for.

## The customer within the company

Suppose you move the developers of a compiler from the supplier's payroll to the customer's payroll. The design company may now own the compiler and have rights to the source code. But does a particular group of designers within the company have much more control over how long it takes to get something changed in the compiler? The designers may still need to explain their problem to people in a different part of the organization who are deciding which requests from dozens of groups to work on first.

On the other hand, suppose there's an expert from the supplier who's working closely with the customer. The expert can diagnose representative cases, authorize or arrange experiments with well-defined limits and help get a change through the qualification process. The designers might get the change sooner that way than they would if their own company owned the tool.

## Knowing what to make

As it gets less expensive to write code with AI, it may become even more valuable for a company that buys its tools to have people who know a lot about those tools. In the first few days after you get a set of unexpected synthesis results, somebody has to recognize the pattern, figure out which semantic distinctions might matter and what you can conclude from the reports, and decide what you could test without committing to a whole project to change the tool. Part of the value of that person is the capacity to decide how much work not to do. They may know a good way of using the tool you've bought, or they may be able to formulate a small request that the supplier can use to develop a general improvement, or they may know why a proposed change that looks straightforward wouldn't be safe.

If the customer outsources the work of understanding what's going wrong with the tools when it outsources the development of the tools, it may lose the ability to use what it's learning to improve the tools. The customer has to depend on other people recognizing a need that its own people can't explain. If the customer keeps the expertise, it'll be in a better position to decide which parts of the tools to make and which parts to buy.

And the supplier may very much want to have customers like that. Those customers can formulate useful requests, recognize what the supplier has done, give the compiler developers good evidence for the difficult cases and understand why some changes that look easy aren't sound. Both sides can benefit when the customer can get a change it can trust in less time.

## Asking the next question

A company that never invents a fundamentally new synthesis algorithm could still get an enormous amount of value from AI. As its engineers find new problems in their experiments, the company could learn about existing techniques and correctly apply them sooner. When the engineers keep having to work around problems, the company could turn some of what it's learned into general improvements to the tool. It would have increased its engineering potential, not just its immediate output.

Sometimes the biggest cost of buying a tool is the time during which you can use it but can't make it better for the decision you have to make. You might still want to buy the tool. But you should put a value on how quickly you can get a new capability that you can trust, and ask who actually controls that time.

You want to be able to investigate the limitations you discover in your tools and get new capabilities in time to help you make the next decision. When you buy an engineering tool, you're also buying some of the conditions under which your future discoveries can be made.
