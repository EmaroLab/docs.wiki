## Rules for ROS workspaces

0. A workspace must be contained in a single folder (a ROS package) and organized in sub-packages. (user created ones)

0. User-defined messages used by more than one package have to be defined in a separate ROS sub-package.

0. When creating ROS packages, the output of the program has to be published on a topic. At least user-defined messages that are published to the output topic, have to be contained in the sub-package mentioned in the previous item. The input/output topics must be listed in the ReadMe.