---
title: "The Lengths I Go for Chicken Rice"
pubDate: 2026-12-20
excerpt: "Extension of the Linear City model of Spatial Differentiation"
tags: ["Microeconomics"]
draft: false
---

In my first semester at NUS, as all economics students do, we learnt about the linear Hotelling model. We have a linear city of length 1 and 2 firms selling homogenous goods, and the firms choose where to locate to maximize profits. Toootally realistic (apart from the maximize-profits part, of course). Jokes aside, I do realize the simplification is needed to understand spatial differentiation.

That very same day, I skipped lunch because I woke up at 1 pm for my 2 pm class. Starved after class, I needed my favorite Hainanese chicken rice, an everyday staple for me. As a naïve, new FASS student, I went to the Deck and got my chicken rice (with extra chicken for protein). Oh, I was so excited! I can’t even begin to explain how the aromatic chicken and the oyster sauce bok choy made my stomach grumble.

Much to my disappointment, it was just full of bones. And if you know how serious I am about my chicken rice, you’d understand how let down and upset I was. I sadly finished my meal and, of course, started thinking about everything else going on in my life, which made me sadder. For example, the micro lecture I had just come from, where everything seemed to fly over my head.

But hey, didn’t the Hotelling model talk about homogenous goods? Alright, homogenous chicken rice. Hmm (stay with me). TechnoEdge is, well, approximately located at a linear distance from the Deck.

![Map of the NUS campus with a red line running from TechnoEdge at the top to The Deck at the bottom](/TaniaClayton/images/hotelling/campus-map.png)

Oh, wow, a thought experiment.

So, the next day, I woke up earlier than 1 pm and went to TechnoEdge to get my chicken rice, and boy oh boy, lives were changed. Not only did it not have so many bones, but it also tasted immaculate. I haven’t been to the Deck ever since.

So now I’ve set up a linear Hotelling model with the Deck and TechnoEdge at either end, selling quality-differentiated products. If I may, for the purpose of this article, assign a higher value for quality/taste to TechnoEdge’s chicken rice: it would move me (an indifferent consumer) more towards the Deck. The formula looks like this once we add a parameter for quality:

$$
P_A - q_A + t\,(x-a)^2 \;=\; P_B - q_B + t\,(x-b)^2
$$

Solving for x gives the location of the indifferent student:

$$
x^{*} \;=\; \frac{a+b}{2} \;+\; \frac{(P_B - P_A) - (q_B - q_A)}{2\,t\,(b-a)}
$$

Here, a is where the Deck is located and b is where TechnoEdge is, both measured in the minutes it takes to walk there. t is the transport cost, basically how much each minute of walking bothers me, so it is measured in S\$ per minute² (mirroring the formula from my lecture notes). P is the price and q is the quality of the chicken rice, both measured in S\$.

Everyone standing to the left of $x^{*}$ walks to the Deck (A), and everyone to the right goes to TechnoEdge (B). Play with the sliders below to see it move:

<iframe
  src="/TaniaClayton/animations/chicken-rice-linear-city.html?v=3"
  title="Interactive Hotelling linear city: sliders for price, quality and walking cost move the indifferent student between the Deck and TechnoEdge"
  class="post-embed"
  loading="lazy"
></iframe>

To explain the formula’s components, here is some intuition on what each part does and how changing it changes the answer:

**$(a + b)/2$ is the midpoint:** If both places sold identical chicken rice at the same price, the indifferent student would stand exactly halfway between them. Everyone closer to the Deck would eat there, everyone closer to TechnoEdge would eat there, and nobody would have a reason to cross campus.

**$(P_B - P_A)$ is the price gap:** If TechnoEdge is more expensive, this is positive and pushes $x^{*}$ towards TechnoEdge, so the Deck wins more students. In my case both charge S\$6.50, so this term is 0 and price has nothing to do with why I switched.

**$(q_B - q_A)$ is the quality gap:** It enters with a minus sign, because better food at TechnoEdge pulls the indifferent student towards the Deck, so TechnoEdge’s demand area grows. Basically, quality works like a price discount: for me, S\$2 of better taste feels the same as paying S\$2 less.

**$2t(b - a)$ is the scaling factor:** It decides how far $x^{*}$ moves for each S\$1 of price or quality gap. If t is higher (students really hate walking) or the two places are further apart, $x^{*}$ barely budges, because the closer place keeps its customers even when the food is worse.

The Deck needs S\$2 of “effective” advantage to win me back, and price and quality are interchangeable in the formula. Each S\$1 is worth about 1.9 minutes of $x^{*}$. So the Deck can either cut its price or improve its quality and I miiiight actually come back.

Sources: Prof. Zhang Lecture notes from Intermediate microeconomics ECA5101 AY2026/27 Sem 1

*Claude was used to code the animation.*
