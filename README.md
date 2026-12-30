# Mario Perales III

I study mechanical engineering at **UT Austin** and work on robot learning, system identification, and sensing. I’m interested in how robots behave when the model they rely on gets something wrong.

## [TwinLoop](https://github.com/Mohnclizzy/twinloop) · When a shorter path fails

I built a PyBullet testbed to compare **1,024 motion plans across 64 simulated KUKA workcells**. A scoring rule rewarded short paths but couldn’t see joint limits. With 16 plans to choose from, it picked a feasible plan in just **1 of 64** cases. Random selection passed the same checks in **42 of 64**.

[![Simulated KUKA arm and task success rates for the path-length critic, random selection and an oracle with access to simulator results.](plan-selection.png)](https://github.com/Mohnclizzy/twinloop/blob/main/docs/failure-case.md)

[Trace the failed plan](https://github.com/Mohnclizzy/twinloop/blob/main/docs/failure-case.md) · [Reproduce the experiment](https://github.com/Mohnclizzy/twinloop#research-experiment)

## More robotics projects

**[BodyAware](https://github.com/Mohnclizzy/BodyAware)** · How quickly can a robot learn that one motor has weakened? A differential-drive simulator fits wheel gains from recent commands and wheel speeds using rolling least squares.

**[Fiber-optic shape sensing](https://github.com/Mohnclizzy/barebones-pipeline)** · A ROS 2 pipeline combines distributed strain, force and motor position. The [NumPy example](https://github.com/Mohnclizzy/barebones-pipeline#try-the-shape-model-without-hardware) reconstructs a 2D fiber shape from synthetic measurements.
