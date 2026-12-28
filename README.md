# Modern Software Engineering (MSE) Coding Standards
This repo documents the motivations behind how I write and lead others to write reliable and resilient code. It's not brief, nor is it complete, but I think it is of value.  But the motivation section at the beginning might be the most interesting, but in the end MSE is designed for 1) correct and 2) maintainable code by a large team at large scale.

Code isn't considered correct unless the evidence of correctness is independently derivable and verifiable. This is just a fancy way of saying that a) one must check, and b) "it works on my machine" does not count ;)--comprehensive testing allows the assertion of correctness to be independently verifiaable.

Code isn't considered maintainable unless it's possible to fix bugs and add features at a velocity independent__ of the size of the codebase and at near-optimal speed. This requires a whole host of practices, best described by SOLID, Hexagonal Architecture, TDD/BDD and DDD. This is still a work in progress and perhaps always will be.

AI Disclaimer:
* None of the words of the manifesto or this README.md were written by AI.
