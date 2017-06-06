### The days before React

Pete Hunt spoke about react in a conference. 

What was the entire world adopting/using at the time? Angular 1.x

#### Angular 1.x

Angular brought in concepts of the MVC pattern used by backend codebases such as C#'s ASP.NET MV, Java Spring and introduced a way of organizing code into a set of constructs. 
* Controllers
* Services
* Constants

etc.

And it introduced 'Dependency Injection', a very common idea to inject services.

Everyone was excited. There were a lot of jobs. A lot of demand. A lot of cool techniques on the front end and books, courses, and conferences, excitement, happiness, frustration etc.

#### React

React came about and introduced new ideas, new paradigms. 

React said - Okay! There are many parts to a user interface. We think in terms of components. You can think of react as the `View` of the MVC.

Although the concept of a component was nothing new, react's docs showed how to think in terms of components.

It gave a technique - Virtual DOM and showed how minimal updates to the DOM could improve the performance of the web.

React said - Components are just JavaScript objects. But you don't need to write JavaScript. Here's a DSL of sorts. JSX.

And now you can think of your code in familiar HTML.

I will convert the JSX for you into the JavaScript.

React became a thing.

Everyone started looking at React.

It became the cool kid in the town. 

Obviously for two reasons:

* The ideas it brought along to the table
* It being a Facebook library.


### The dawn of Facebook open source adoption

Facebook's react created waves.

Everyone studied react. 

The cycle followed. Books, courses and stuff like that.

A big question however for any engineer using new things, languages, technologies, tools is - how do i design and architect systems and applications?

This is a challenge.

The biggest question is - How do i articulate various responsibilities viz. data fetches, application data, various other responsibilities, if i start using react.

### Flux

Facebook Engineers are no different from other engineers. They are human beings.

They would definitely have the same questions - how do we architect our applications.

One day, at a conference, Jing Chen introduced - Flux. 

Flux is a strategy to build application architecture using react.

Since teams inside Facebook are using react. Now they need to come with a mental model. 

Absolutely necessary inside any team.

It introduced to the world flux to the world like this:

> Flux is the application architecture that Facebook uses for building client-side web applications. It complements React's composable view components by utilizing a unidirectional data flow. It's more of a pattern rather than a formal framework, and you can start using Flux immediately without a lot of new code.

### The flux concepts

What flux is - is a way. An approach. A mental model. A pattern. However you want to think about it.

With each model/pattern you have to introduce concepts.

And the concepts maps to words.

The set of concepts becomes a vocabulary.

Each concept also represents responsibilities.

In this context, the approach taken by the flux team is: How does data flow in an application?

They said - it is a unidirectional data flow.

And flux enables to think about the system like that. 

It makes the system predictable.

Thus to make this happen, you have:

* Dispatcher
* Stores
* Actions
* Action Creators
* Views
* Controller Views

Each of this is a keyword. It means something. It has a certain role in the system.

And we need to figure how to fit the pieces together.

### Confusion

Flux - An approach/pattern/mental model or a framework?

This is an initial question that propped up in ever developer's mind.

Since there was a github repository that mapped to some concepts, but facebook talked about/advertised flux as a pattern.

For instance, you could use the Dispatcher, from the flux library.

And the examples demonstrated the usage of the library.

There was no ecosystem that had developed yet and the docs used certain terms and the examples used other terms.

An instance of this is the word 'actions' and the file that contained the set of actions as 'constants'.

And not having enough examples to represent and teach how to think about this system as a whole.

To make sense of a model and build out applications is really really hard.

You have to use the approach to build a system and then you come across various issues that are potential questions to you as an engineer.

Then what happens if you don't find answers.

One of wwo things can happen.

* You are frustrated and give up. And curse everything.
* You invent your own mechanisms.

### Community : The rise of flux-like models

When something is abstract and people do not have a good grasp of a model, and there are no constraints, people will try to make things simpler. At least in their heads.

Some people like to make it available to other people as well.

Thus arose a set of models on the web, each bringing in their own thinking, as an improvement to the flux model.


### redux


