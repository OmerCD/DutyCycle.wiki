# Player Skills and Stats

CPU wars will be conducted on many dimensions and every skill will have impact on some of them.

* Prestige. This influences API development and its speed through reaching as many software developers as possible. Player consumes this pool of points to create an API that is accepted by market. Winning in benchmarks adds to pool, losing subtracts from it. APIs used in professional NPC computers add to pool, failed ones deplete it. No value range limits which makes negative prestige possible so player would need hardwork to gain reputation in software (then hardware) market.

* Prestige gain rate. This increments consumable prestige points each turn. Winning a benchmark also increses this skill on top of adding to prestige pool so this skill is very important from very beginning. When player gains a new level, skill points can be spent on this skill to compensate lost benchmarks negative prestige effects. Value range is 1 to 100. 

* Research and Development. Used to unlock many options from more advanced logic modules for CPU design to lowering size of transistors. This is consumable like prestige and is increased with dedication of money+time to a team of workers. For example, unlocking a 64-bit FPU from a 32-bit FPU needs M amount of R&D points and that needs X amount of game turns and Y amount of money while Z amount of workers would be busy. If corporation is not capable, can offload it to another company giving only money and time. Value range is 0 to infinity. 

* Research and Development gain rate. Increments R&D pool so it can be used for any new part to empower new CPU designs. Value range is 1 to 100.

* Logical optimization. 1 to 100 value range. Decrements latencies of various modules such as FPU and CACHE, fits more microopcodes into a microop cache(converging to a limit though, just like latency) and makes more effective datapath choices between multiple BUSes and modules that shows scheduler efficiency. Generally indirectly effects IPC(instruction per cycle) and overall CPU performance or its scalability(for super computing). Works with physical optimization to unlock new technologies on top these.

* Physical optimization. 1 to 100 value range. Affects power efficiency, die-area efficiency, shrinking transistor size, lowering voltages.

Example: 

`transistor size = ((100 micrometer) - ( logical_op / 100 )*(80 micrometer) )/(pow(2,(1+(12*physical_op /100)))/2) `

transistor size starts with 99 micrometers and ends at around 1 nanometer. 

**(tamamlanacak)**
***
