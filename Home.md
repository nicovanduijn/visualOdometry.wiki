Welcome to the visualOdometry wiki!

A full written report on the pipeline can be found [here](https://docs.google.com/document/d/1SfqApi2_Nbk793pwqlJE1eLRQemyRooTCnKwpNRQTrA/edit?usp=sharing)

An overview of the performance of this pipeline can be found [here](https://www.youtube.com/watch?v=7DpAWUQQgVU)

state is defined as struct containing: % * landmarks: 4xN (homogeneous coordinates) % * keypoints: 2xN % * candidate_keypoints: 2xM % * candidate_keypoints_1: 2xM % * candidate_pose_1: 12xM % * pose: 3x4 % * K: 3x3 % * discard 1xN % * candidate_discard 1xM % * init_counter 1x1 % * landmarkBundleAdjustment_struct: struct % * previous_keypoints (for plotting only) % * previous_candidate_keypoints (for plotting only) % * new_candidate_keypoints (for plotting only)


