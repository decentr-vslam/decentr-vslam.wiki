# Troubleshooting Bugs

## Distributed Trajectory Estimation Repo Bugs
If the Distributed-Mapper is not building correctly, edit the CMakeLists.txt file in the cpp folder by commenting out the following lines as shown below:

```
# add_executable (checkOutliers  scripts/checkOutliers.cpp)
# target_link_libraries (checkOutliers distributed-mapper boost_system gtsam)
# install(TARGETS checkOutliers DESTINATION bin)
```