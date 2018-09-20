## Overview

This project should simulate synchronous digital logic circuits. The focus is to create a useful learning tool for those with little knowledge of the topic, over a precise accurate model.

## Requirements specification

Users should be able to:

1. Build synchronous digital logic circuit components onscreen
2. Add wires between components
3. View existing components as a black box in a bigger circuit
4. Be told where a circuit is invalid (asynchronous)
5. Add inputs, which can change on each clock tick
6. Clearly see the output values
7. Clearly see the values on each wire
8. Recognise where the value on a wire/ output is invalid
9. Simulate a single clock tick or gate delay
10. View the circuit as an animation
11. Change the clock speed while animating to see the effect of overclocking
12. Save/ load circuits / components

Non-functional requirements:

13. Must be suitable for those with little or no knowledge of digital circuits
14. Must be usable without large amounts of external documentation
15. Run on University of Glasgow system computers
16. Simulate circuits up to the size of RTM circuit used in first year compsci at a reasonable speed (desirable)
17. Improve upon existing systems, likely in terms of usability (desirable)

Further goals:

18. learning tools, e.g. a tutorial on circuits for new users
19. more complex analysis tools, e.g. easy to read textual view of inputs/ outputs