# Mirabeau
> Case Study over **The CMD FED in the Wild** door **Dave Bitter** een Frontend Experience Developer die gespecialiseerd is in interactive web applications en een ziet zichzelf ook als een "Full stack" front end Developer. En door Alexander Muntz, een Senior Designer en Art Director, die zich focust in visual design, branding, brand strategy en een beetje in animation & 3D. Zijn beide werkent bij Mirabeau.

# Wat doet Mirabeau?
Mirabeau is een full-service digital agency.

# Onderwerpen van vandaag
1.	The power of t-shaped front-end developers
2.	Solving the biggest problem we had with single page application frameworks

# The power of t-shaped front-end developers
How are we/  CMD FEDs different from others?
We need to differentiate ourselves.

The front-end experience developer (FXD)

The profile
-	Expertise in front-end development
o	T-shaped T-shaped front-end developer
-	Knowledge in visual design
-	Knowledge in interaction design

Front-end experience development Guild – Visual Design Guild – Interaction Design Guild = The interactive department

This impacts the design process

Several stages in which the FXD operates together with design
-	Concepting
-	Design production (pixel perfect, animatie)
-	Design review
-	Browser handoff
-	Development review
-	Documentation

From MiraBlog to Lely Used
We designed the MiraBlogs side-project entirely in the browser. (and why not?)

The Lely Used project:
-	Lely builds autonomous robots for farming
-	They want to own the second hand market through a new refurbishment platform
-	Just a couple of waves to realise an MVP
-	The project called for a high-paced and multidisciplinary approach

For Lely Used the final design is in the browser. (That’s the single source of truth)

## Solving the biggest problem  we had with single page application frameworks (for the MiraBlog, Lely Used project and more)
“React.js is bad because without JavaScript.. and performance.. vanilla is perfect”
“And I agreed, mostly.”
“So how should we do this?”
“Good ol’ progressive enhancement”
We always build progressively enhanced
-	HTML (structure)
o	Accessibility
o	SEO
o	Stop reinventing the wheel
-	CSS (presentational)
o	Enhance UX (progressively)
o	Mobile first
-	JS (Behavioral)
o	Enhance UX (progressively)
o	Always vanilla, unless there is a need for a SPA framework (e.g. Reat.js)
o	Performance focused

Server-side rendered website/application
Sitecore (ipv Node.js)

Client-side rendered website-application
React.js

Voor React kiezen kost teveel

Next.JS
“The react.js framework for production”

Next.js amongst other things, solves the problem of..
-	No server-side rendering SSR
-	Slow initial page load (page and data caching)
-	SEO
-	Non-JS users

We can now have the benefits of botg SSR and CSR
High level overview of what we’re focusing on today
-	Render the page on the server (SSG or SSR)
-	Hydrate the page on the front-end
o	Similar to how React.js loads in the DOM, but the Dom is not empty (smart loading)

Other features we didn’t cover (and roadmap)
-	SSR (serverless), SSG or mixture
-	Automatic code splitting
-	Integrated (serverless) API
-	Critical CSS (roadmap) 
-	Auto image optimization
-	And more, visit Next.js website for more information

What should I take away from this?
-	Always build progressively enhanced
-	(SPA) Frameworks are absolutely fine
o	Use when it makes sense for your project
o	Research how to still support each layer
o	They’re just abstractions, learn the foundation
-	Separate hype with proven and well supported frameworks

