cmake_minimum_required(VERSION 3.5)
project(turtlebot3_nav2_astar)

find_package(ament_cmake REQUIRED)

install(DIRECTORY
  launch
  config
  DESTINATION share/${PROJECT_NAME}
)

ament_package()

