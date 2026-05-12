# ROS Services and Topics

## Requesting FSM State

Service: `/namespace/set_fsm_state`
Service Type: `robot_msgs/srv/SetFsmState`

Request: `string state`
Response: `bool success, string messasge`

Valid States:
```
RLFSMStatePassive
RLFSMStateGetUp
RLFSMStateGetDown
RLFSMStateRLLocomotion_Dreamwaq
RLFSMStateRLLocomotion_DreamwaqSpeedy
RLFSMStateRLLocomotion_HimLoco
```

Query current state topic: `/namespace/fsm_state`

Topic Type: `robot_msgs/msg/FsmState`

Topic QoS: Transient Local + Reliable + Keep Last (1), similar to ROS1 latched topic

### Example State Change
```
ros2 service call /go2_1/set_fsm_state robot_msgs/srv/SetFsmState "{state_name: RLFSMStateGetUp}"
ros2 service call /go2_1/set_fsm_state robot_msgs/srv/SetFsmState "{state_name: RLFSMStateGetDown}"
ros2 service call /go2_1/set_fsm_state robot_msgs/srv/SetFsmState "{state_name: RLFSMStateRLLocomotion_Dreamwaq}"

```