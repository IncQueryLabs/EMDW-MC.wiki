Back to Scalability Evaluation [main page](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation)

### Results of scalability evaluation tests

We have run two series of measurements, the first used a small initial model (Ping-Pong) which was scaled up to both higher number components and more complex component internals, while the second used the EATF input model which was scaled up to multiple components by copying the original.

#### Results of Ping-Pong

The following graph shows the total runtime of the complete Model Compiler workflow as defined by the [[simple run scenario|Scalability-Evaluation---Benchmark-description#simple-run-scenario]].
The results corresponding to a given series (e.g. `4x pingpongsimple`) all use models that contain the same number of components (4 in this example), while the size of components are used as the X axis. Note that on all graphs, both axes use log2 scales.

![Time of complete workflow for Ping-Pong](./Scalability_Evaluation/results/pingpongsimple_performancetest_completeworkflow.png)

###### _Figure 1. Evaluation time of complete workflow for Ping-Pong_

The next figure shows the same series but with only the runtime of compiling the rALF action codes in all components. You can clearly see that the majority of the time is spent in this phase (114 out of 136 seconds in the largest case). This means that in the current version, rALF compilation is the bottleneck. We identified several factors in the rALF compilation process that can be improved later to speed up this phase.

![Time of initial body compilation for Ping-Pong](./Scalability_Evaluation/results/pingpongsimple_performancetest_bodycompile_init.png)

###### _Figure 2. Evaluation time of initial body compilation for Ping-Pong_

We have also measured the incremental performance of the model compiler as defined in the [[run with modification scenario|Scalability-Evaluation---Benchmark-description#run-with-modification-scenario]].
The figure below shows the total runtime for a single Modification cycle, where the modification involved changing the internal structure of a single component. In this case, only the modified component is compiled again. It is clear that such incrementality is very efficient for models with multiple components.

![Time of modification cycle for Ping-Pong](./Scalability_Evaluation/results/pingpongsimple_performancetest_modifycycle.png)

###### _Figure 3. Evaluation time of modification cycle for Ping-Pong_

As before, we provide the runtime results for the rALF code compilation only, to show that it takes up a considerable time in this case as well.

![Time of body compilation in modification cycle for Ping-Pong](./Scalability_Evaluation/results/pingpongsimple_performancetest_bodycompile_incr.png)

###### _Figure 4. Evaluation time of body compilation in modification cycle for Ping-Pong_

The following two graphs show memory usage data after the rALF action code compilation and file synchronization phases. It is apparent that such measurements are not very exact due to the nature of Java garbage collection and heap management. However, it is possible to glean some overall information on the memory usage of the model compiler for larger models.

![Memory usage at the end of the body compilation for Ping-Pong](./Scalability_Evaluation/results/pingpongsimple_performancetest_memory_bodycomp.png)

###### _Figure 5. Memory usage at the end of the body compilation for Ping-Pong_

![Memory usage at the end of the file synchronization for Ping-Pong](./Scalability_Evaluation/results/pingpongsimple_performancetest_memory_filesync.png)

###### _Figure 6. Memory usage at the end of the file synchronization for Ping-Pong_

#### Results of EATF

The same graphs are created for the EATF model as well. In this case, the X axis is the number of components in the model. Each component is a copy of the original EATF component.

![Time of complete workflow for EATF](./Scalability_Evaluation/results/EATF_completeworkflow.png)

###### _Figure 7. Evaluation time of complete workflow for EATF_

Since the EATF model contains a lot of rALF action code, the ratio of rALF compilation is even higher in this case (335 out of 344 seconds for 8 components).

![Time of initial body compilation for EATF](./Scalability_Evaluation/results/EATF_bodycompile_init.png)

###### _Figure 8. Evaluation time of initial body compilation for EATF_

The EATF model contains very complex components, therefore the incremental compilation of even one component takes time. Note that since the complete component has to be transformed, the modify cycle also includes cleaning up before re-compilation.

![Time of modification cycle for EATF](./Scalability_Evaluation/results/EATF_modifycycle.png)

###### _Figure 9. Evaluation time of modification cycle for EATF_

![Time of body compilation in modification cycle for EATF](./Scalability_Evaluation/results/EATF_bodycompile_incr.png)

###### _Figure 10. Evaluation time of body compilation in modification cycle for EATF_

![Memory usage at the end of the body compilation for EATF](./Scalability_Evaluation/results/EATF_memory_bodycomp.png)

###### _Figure 11. Memory usage at the end of the body compilation for EATF_

![Memory usage at the end of the file synchronization for EATF](./Scalability_Evaluation/results/EATF_memory_filesync.png)

###### _Figure 12. Memory usage at the end of the file synchronization for EATF_