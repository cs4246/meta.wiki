To be updated!

<!--
# Assignment 1

## Programming Tasks

* *Error: No such file or directory: 'sas_plan':*
    * make sure to call the `gen.generateDomainPDDL()` function at the end of `generateDomainPDDLFile()` function.
    * otherwise, this means the pddl solver cannot find a solution for the problem description you generated, please check your codes and logic.
* *In task 2, will the agent loop like the cars?*
    * No, only the cars loop.
* *How to set the agent speed to (-3, -1) in task 2?*
    * You need to manually change the `agent_speed_range` when making the evnrionment (in test function):
    ```
    env = gym.make('GridDriving-v0', lanes=LANES, width=WIDTH, random_seed=RANDOM_SEED, agent_speed_range=(-3, -1))
    ```
* *Why doesn't my newly added actions work in task 2?*
    * You need to add your action names in both simulateSolution and generatePlan functions as the original actions did. **Note: the two functions are different! Don't use env.step in generatePlan.**

# Assignment 2

## Homework

* *When the venture fails, is there a choice to either choose to keep the current production unit or to have new production unit, right?*
    * Yes, there will be a choice to either keep the current unit or have a new unit.

## Programming Tasks

* The last local test (index 5) seems not passable in the mcst task, you can focus on the first 5 (index 0-4) tests.
* *What is the base of log in UCT equation in MCST task?*
    * It's `e` by default, you can refer to the lecture slides.
-->