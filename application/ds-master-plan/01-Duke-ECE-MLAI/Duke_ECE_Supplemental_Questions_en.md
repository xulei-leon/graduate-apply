# Electrical and Computer Engineering Supplemental Questions

*Hongyi Xu | Duke University | M.S. in Electrical and Computer Engineering | Machine Learning & AI | Fall 2027*

[Duke Graduate School — Application Requirements](https://gradschool.duke.edu/academics/programs-degrees/electrical-and-computer-engineering-ms/)

## Q1. Work Experience After Undergraduate Studies

> For applicants with work experience post-undergraduate studies, please describe how your work experience prepares you for graduate studies in ways not reflected by your undergraduate academic record.

Not applicable. I am completing my undergraduate degree at the University of Toronto and expect to graduate in June 2027.

## Q2. Programming Languages and Proficiency

> List programming languages you have used in the past and your proficiency level with each.

**Python — Proficient**

Python is my primary language for scientific computing and machine learning. My coursework at the University of Toronto covered data structures, object-oriented programming, numerical methods, and neural networks. I use NumPy for multidimensional array operations and numerical analysis, and PyMC for Bayesian modeling.

For my MaNGA research, I independently developed a Python pipeline to analyze rotation curves from 620 galaxies. I used PyMC to run Markov chain Monte Carlo simulations, assessed convergence, and combined posterior samples across galaxies for population-level inference. I documented the code and analysis steps for reproducibility.

In my work with a professor at University College London, I wrote Python code to extract kinematic features from simulated Higgs events, train multilayer perceptrons, and compare performance across feature sets and random seeds.

## Q3. Motivation for Changing Fields

> For applicants with backgrounds in fields other than Electrical or Computer Engineering, please describe your motivation in changing fields.

I chose physics because I wanted to understand natural phenomena through mathematics and experiments. My first sustained experience with independent computational modeling came when I studied dark matter halos using MaNGA survey data. I found that I enjoyed translating a physical question into code and testing the assumptions behind the model as much as I enjoyed studying the galaxies themselves.

While training neural networks to select simulated Higgs events, I began to wonder how my choice of inputs shaped what the network could learn. For example, if I gave a network information about each of four leptons, what would it gain from an additional feature describing their collective motion?

PHY359H1, Understanding Neural Networks using Physics, showed me another connection between the two fields. In my research, I had used neural networks to study physical systems. In class, I saw how ideas from physics could guide the design of optimization algorithms and neural network architectures.

That experience drew me to ECE. By studying signal processing alongside machine learning and optimization, I want to learn how to decide which physical relationships to encode in the inputs, which to build into the model, and which to let it learn from data.

After my master’s degree, I plan to pursue a Ph.D. in machine learning. I want to develop domain-specific models for scientific research and test when incorporating physical knowledge helps them generalize reliably to new settings.

## Q4. Electrical or Computer Engineering Coursework

> Name and briefly describe the content of the three Electrical or Computer Engineering courses you have taken, if any, that were the most advanced or had the greatest impact on your interest in our graduate program.

I am a Physics Specialist at the University of Toronto and have taken no formal ECE courses. My closest preparation comes from three physics courses.

PHY250H1 (Electricity and Magnetism) covered electric and magnetic fields and electromagnetic induction. PHY350H1 (Electromagnetic Theory) extended this work to Maxwell’s equations in matter and electromagnetic waves. In PHY424H1 (Advanced Physics Laboratory), I gained experience with experimental measurements, data acquisition, and uncertainty analysis.

## Q5. Related Technical Coursework

> Name and briefly describe the content of the three courses you have taken in related technical areas (Computer Science, Mathematics, Statistics, Physics, etc.) that were the most advanced or had the greatest impact on your interest in our graduate program.

**1. CSC148H1 — Introduction to Computer Science**

This course covered abstract data types, data structures, object-oriented programming, encapsulation, recursion, and program efficiency. Programming assignments taught me to break complex problems into modules and choose data structures suited to each task. I applied those lessons in my research by organizing data processing, model training, and statistical analysis into reusable components that I could test separately.

**2. PHY407H1 — Computational Physics (Completed Fall 2026; final grade pending)**

I used Python to study numerical integration and differentiation, methods for solving linear and nonlinear equations, eigenvalue problems, Fourier analysis, differential equations, and Monte Carlo methods. Comparing numerical methods taught me to weigh accuracy and stability against computational cost. I now bring that perspective to machine learning, especially when assessing whether the additional computation required to train a model leads to a meaningful improvement in performance.

**3. PHY359H1 — Understanding Neural Networks using Physics (Completed Fall 2026; final grade pending)**

We used analytical and numerical methods to study how neural networks learn. Topics included classification and regression with fully connected networks, residual networks, transformers, normalizing flows, and diffusion models. I was particularly interested in physics-inspired optimizers and activation functions. They led me to distinguish between the relationships a network can represent and the ones it actually learns with a given optimization method.
