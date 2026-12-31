# TM01Sim TCP v1

Native simulation runs in Unreal Engine. Use one stream socket per client thread. All command examples target the virtual machine only.

* Default listener 127.0.0.1:18490. The server accepts up to eight sockets. Plain TCP, no TLS. Keep the listener on loopback and use SSH port forwarding for remote connections. Never expose it to the internet.
* The first line must be sent within 3 s. Idle authenticated connections expire in 10 s. Send a single flat ASCII JSON object ending with LF, no nested objects or arrays, under 2048 bytes. Always consume one complete reply before sending the next request. Use separate sockets for camera and actuator traffic. Do not pipeline commands.
* Reply framing is a 4-byte unsigned **big-endian** length followed by that many UTF-8 JSON bytes, then exactly the number of raw JPEG bytes specified in the optional `bytes` field. Read in a loop to handle partial TCP delivery. Bound incoming lengths to 4 MiB. Invalid authentication or malformed frames can close the connection. Protocol errors contain `ok:false` and `error`.
* The first request is `{"op":"hello","key":"<your private key>"}`. Use the value in %LOCALAPPDATA%\TM01Sim\Saved\Sim\access.key, without line endings. Never include this value in diagnostic logs. The accepted reply reports version 1 and watchdog_ms 350.
* Use nonnegative integer sequence numbers increasing per connection. No automatic retries. A drive lease expires 350 ms after the last accepted drive per host monotonic time. Stopping is evaluated on the next simulation step. Reconnection requires new authentication and commands. Sending state requests never renews the lease.

## Requests

| Request | Result |
|---|---|
| `{"op":"state"}` | Current telemetry. Read-only in both modes. |
| `{"op":"drive","seq":1,"left":0.4,"right":0.6,"blade":false}` | Track linear velocities in m/s from −2 to 2. Positive forward. One controller at a time in API mode. Send at 10–20 Hz. No remote unlock or mode switch. |
| `{"op":"stop"}` | Latched emergency stop. Press Enter locally after correcting the condition. |
| `{"op":"fence"}` | Outer polygon vertices (`polygon`), keep-out exclusion rings (`holes`, e.g. pond), and swept safety radius in metres. The operator edits the fence on the simulator. |
| `{"op":"camera","eye":"front"}` | 960 × 540 JPEG, 90° horizontal field of view. Use rear for the second camera. Up to about 10 unique frames per simulated second per eye. Check time to discard duplicates. |

For a rigid differential drive with track separation 0.50 m, left = linear velocity − 0.25 × yaw rate and right = linear velocity + 0.25 × yaw rate. This converts a setpoint only. Ground slip, torque limits and collisions determine actual movement.

## Telemetry

SI units unless specified. Local right-handed frame with +X initial forward, +Y left, +Z up. Body coordinates are forward, left, up. Heights are relative to the starting ground. Simulation time is independent of UTC and may advance slower than wall time. Index zero always denotes the left track.

| Field | Meaning |
|---|---|
| time, frame, reset_id | Simulation seconds, step counter and reset sequence. A state reply samples the most recently available game-thread data. |
| mode, lease, stop, tripped | manual or api, active owner, emergency stop, battery or thermal lockout. Restart the app to clear a battery trip. |
| clearance, limit, breach | Signed polygon distance minus 0.51 m body envelope, permitted speed fraction and latched boundary, rollover or terrain loss interlock. |
| pose, velocity | Simulation truth [x,y,z,roll,pitch,yaw] in m and rad, body velocity [vx,vy,vz] m/s. |
| accel, gyro | Specific force including gravity at rest and angular velocity in body axes, m/s² and rad/s. |
| wheel_radius, tracks, distance, encoder | Effective radius in m, belt speeds, integrated sprocket travel in m, and 2048 counts per effective revolution. |
| slip, current, motor_c | Belt minus contact speed, signed motor current A, winding temperature °C. |
| battery, blade_rpm | [voltage V, discharge A, charge fraction, pack °C] and cutter shaft rpm. |
| grass_cells, grass_contacts, cut_m2, contact_ns | Active clumps, track contacts, cumulative cut area from 6 cm cells, most recent lateral collision impulse in N·s held for 250 ms. |
| scan_time, scan | Time and 360 horizontal range samples from −π in 1° increments around +Z. Values of 25 m mean no return. |
| sonar, radar | Four simulated cones (front, left, rear, right), 4 m cap. Front/rear target estimates [range, body bearing, closing speed], 30 m cap, based on range rays rather than an RF waveform model. |
| gnss_local | Approximate planar fix in local metres with bounded synthetic noise. No absolute GPS or RTK accuracy claim. |

## ROS 2

The private project contains the ready-to-run bridge and checks. Topics below use the default root namespace. Use a separate ROS domain from any real robot. Keep cmd sources exclusive.

| Topic | Message |
|---|---|
| /tm01/cmd_vel, /tm01/tracks | geometry_msgs/Twist or std_msgs/Float64MultiArray [left,right] |
| /tm01/blade, /tm01/estop | std_msgs/Bool. Blade requires live motion commands, including zero speed. E-stop only latches on true. |
| /tm01/odom, /tm01/truth | nav_msgs/Odometry from wheel counts and geometry_msgs/PoseStamped in map from Chaos. odom starts from bridge attachment and drifts with slip. |
| /tm01/scan, /tm01/imu, /tm01/joint_states | sensor_msgs/LaserScan, Imu, JointState |
| /tm01/front/image/compressed, /tm01/rear/image/compressed | sensor_msgs/CompressedImage with JPEG payload |
| /tm01/sonar/{front,left,rear,right}, /tm01/radar | sensor_msgs/Range, std_msgs/Float64MultiArray with two consecutive triples |
| /tm01/gnss_local, /tm01/battery, /tm01/status | geometry_msgs/PointStamped, sensor_msgs/BatteryState, std_msgs/String with JSON |
| /tf, /tf_static, /clock | odom → base_link and fixed sensor mounts. Clock publication is optional. |

Use sensor-data QoS for camera, laser, IMU and sonar. The bridge deliberately does not assert a map → odom transform. Localization software can supply it.
