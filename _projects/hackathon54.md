---
title: "From drone video to a tactical situation map: an intelligence (ISR) platform built in 35 hours"
kind: computer vision · data fusion · hackathon
period: dec 2026
order: 2
home: true
summary: |
  Hackathon 54 is a defense hackathon hosted by a French Army regiment. Our team of four took on
  its <em>Intelligence (ISR)</em> challenge, which we solved in <strong class="hl">35 hours</strong>.
  The brief: exploit the intelligence collected by drones to build a tactical situation map
  (SITAC) in near real time, through an open and fully controlled command-and-control (C2)
  system. We built the whole chain, from the drone video to geolocated, rated entities on a 3D
  map, designed and tuned for the needs of the regiment, and finished
  <strong class="hl">1st</strong> on the challenge.

  Detection, fusion and storage run on our own machines, in Docker containers, with no cloud
  API. On the map, each object has an uncertainty circle and a NATO rating of its source and
  credibility. Both improve as other observations confirm the object.
figure:
  src: /assets/img/projects/hackathon54.mp4
  width: 900
  height: 506
  alt: "Animated tour of the 3D tactical map over satellite imagery. Friendly units appear first, then enemy radio emitters in groups of three, each inside a dashed uncertainty circle. The view then zooms in on the emitter identified as directing the network and opens its information card, with its rating."
  caption: "A fully scripted signals intelligence scenario, placed on an arbitrary location: enemy radio emitters appear on our tactical map as they are intercepted, each in its direction-finding uncertainty circle, until the one directing the network is identified and a drone is sent to check it."
kv:
  setting: defense hackathon (French Army regiment), team of 4, 35 hours · 1st on the challenge
  methods: yolo26 · bot-sort · camera-ray geolocation · monte-carlo uncertainty · kalman filter fusion · nato rating (a–f, 1–6)
  stack: python · ultralytics · opencv · fastapi · sqlite · websocket · docker · god's eye view (3d globe)
---

We designed the platform as three services, linked by an API contract written in the first
hours: a video worker, which turns the drone stream into observations; a backend, which fuses
them into tracked entities; and a 3D map, which displays them. The contract is published as an
OpenAPI specification, so other sensors or analysis services can feed the backend, and each
one may only report for the sources it is authorized for. With the contract fixed early, the
four of us could build the services in parallel.

The worker reads the drone video, from a live RTMP stream or a recorded file, and runs a YOLO26
detector locally, pre-trained on COCO and not fine-tuned, keeping only people and vehicles.
BoT-SORT assigns an identity to each object. A track is reported only once it has been seen in
at least three frames with enough confidence, which filters out fleeting false positives. Each
confirmed track then sends one report per second to the backend.

The detector gives a box in pixels, but the map needs coordinates. To get them, we flew three
flights on site with a DJI Avata 2 and replayed each video with its flight log. Video and log
do not start at the same time, so we aligned them by correlating the rotation of the image,
measured by optical flow, with the yaw recorded in the log. Each box is then geolocated in two
ways. The first casts the camera ray through the bottom of the box, through a fisheye lens
model, and intersects it with the ground. The second combines the bearing with a range
estimated from the object's apparent size. The two estimates are fused by inverse-variance
weighting, and the uncertainty radius comes from a Monte-Carlo perturbation of attitude,
height, GPS position and focal length.

The backend fuses observations into entities. Each entity follows a constant-velocity Kalman
filter. Its position is predicted between measurements, its uncertainty grows with the age of
the last measurement, and a measurement from a less credible source counts less. A new
observation joins an entity if it falls within three standard deviations of the predicted
position. Each entity is rated on the NATO scale, with source reliability from A to F and
information credibility from 1 to 6. Its credibility improves when independent platforms see
the same object, and a doubtful entity can be assigned to a drone, which confirms or refutes
it. Every change is pushed over WebSocket to the 3D map. For the map, we reused
[God's Eye View](https://github.com/bilawalsidhu/gods-eye-view), an open-source 3D globe by
Bilawal Sidhu (MIT license), which we stripped down and adapted. It shows the entities as
APP-6-style symbols with their uncertainty circles, and operators can add a report or correct
an entity directly on the map.

The core of our final demo was a side-by-side render: the drone video, each detection
labelled with the entity it was fused into, next to the map filling in at the same time. This
render is confidential to our client, the regiment, so it is not shown here; the animation
above uses a fully scripted scenario instead. Two limits remain. The live stream from the
phone carries no telemetry, so real geolocation only works on replays of recorded flights. And
the geolocation was benchmarked on simulated data but not yet validated against ground truth.
