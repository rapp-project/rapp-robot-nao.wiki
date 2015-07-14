[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-dynamic-agents) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Implementation-of-dynamic-agent)

-----

Rapp API functions are functions which can be used for implementation of dynamic agent. They deliver core agent services.

## List of RAPP API functions
   * [Communication Functions](#communication-functions)
   * [Vision Functions](#vision-functions)
   * [Navigation Functions](#navigation-functions)
   * [DA Status Functions](#da-status-functions)

-------
### Communication Functions
-------
#### textToSpeech(std::string text);
   * <b>Input</b>: string: text

   * <b>Output</b>: success on speak request

   * <b>Description</b>: Given a text message, the robot says the specified string of characters while using speakers. Uses the default language.

-------
#### textToSpeech(std::string text, std::string language);
   * <b>Input</b>: string: text, string: language

   * <b>Output</b>: Success on speak request.

   * <b>Description</b>: Given a text message with language flag, the robot says the specified string of characters while using speakers. Uses the given language.

-------
#### playAudio(std::string file_path, double position, double volume, double balance, bool play_in_loop)
   * <b>Input</b>:
      * std::string file_path - absolute path of the file
      * double position - position in second where the playing should begin
      * double volume - volume requested [0.0 - 1.0]
      * double balance - Stereo panorama requested (-1.0 : left / 1.0 : right / 0.0 : center)
      * bool play_in_loop - true -- play file in loop; false -- play once from given position

   * <b>Output</b>: Success on play audio request.
   * <b>Description</b>: Method which calls ros service rapp_play_audio. It causes nao robot plays audio file.

-------
#### stopAudio()
   * <b>Output</b>: success on stop audio request.
   * <b>Description</b>: Method stops all files that are currently being played.

-------
#### wordSpotting(dictionary, size_of_dictionary)

   * <b>Input</b>: 
      * std::string dictionary[] - database of recognized words
      * int size_of_dictionary - size of the dictionary

   * <b>Output</b>: Detected word or if word was not detected then it returns "Empty"

   * <b>Description</b>: Given small database of recognized words (for example: [Alarm, E-mail, Hazard, Exit] ). It recognizes the words included in the database and returns the word, which was detected with the highest probability. 

   * <b>Note</b>: User should speak clearly into the microphone located on the front of the robot head. It works for a small dictionary of words.

-------
#### microphoneEnergy(std::string name);
   * <b>Input</b>:
      * std::string name - selected microphone ("front", "left", "right")

   * <b>Output</b>: 
      * int energy - detected energy level

   * <b>Description</b>: This function returns the detected energy by the selected microphone.
   * <b>Note</b>: Needed for the captureAudio(std::string file_path, float waiting_time, int microphone_energy).

-------
#### captureAudio (int time)
   * <b>Input</b>: recording time duration

   * <b>Output</b>: std::string audioUrl (audio file path and name)

   * <b>Description</b>: Given time duration of the recording and the destination file path, it records the sound from the NAO microphones by the desired time, and saves the file in the ogg extension.

  Audio file is recorded as a file: "/home/nao/ws_rapp_applications_nao/nao/data/mail/sounds/rapp_email.ogg"

<b>Note</b>: Required by the ”email sending” behavior. 

-------
#### captureAudio(std::string file_path, float waiting_time, int microphone_energy);
   * <b>Input</b>: 
      * std::string file_path
      * float waiting_time
      * int microphone_energy

   * <b>Output</b>: std::string audioUrl (audio file path and name)

   * <b>Description</b>: This function records the audio message. Recording stops after a specified time (waiting_time in [s]), if sound with a sufficient energy level (microphone_energy) was not detected during this time (microphone_energy should be > 1700 (noise)). It saves the file in the ogg extension.

   Example of the audio file path: "/home/nao/ws_rapp_applications_nao/nao/data/mail/sounds/rapp_email.ogg"

-------
#### voiceRecord(bool startRecording, std::vector<unsigned char> &audio_buffer_vector);
   * <b>Input</b>: 
      * bool startRecording - For starting or stopping the recording of audio message to the buffer
      * std::vector<unsigned char> &audio_buffer_vector - audio buffer

   * <b>Output</b>: audio_buffer_vector

   * <b>Description</b>: Records the audio message to the buffer until the startRecording parameter was set to false.
   * <b>Note</b>: The buffer vector may be released after sending.

-------
#### sendEmail (owner_email, owner_password, to_email)
   * <b>Input</b>: 
      * owner_email - email address from a message will be send
      * owner_password - password to an email given in owner_email
      * to_email - destination email address

   * <b>Description</b>: Sends a recorded audio file "/home/nao/ws_rapp_applications_nao/nao/data/mail/sounds/rapp_email.ogg" from owner_email to to_email.

#### T getParameter(std::string name)
   * <b>Input</b>: 
      * name - it is a name of a parameter from ros parameter server 

   * <b>Description</b>: Gets a parameter called ```name``` from a ros parameter server.
 
-------
-------
### Vision Functions
-------
#### cv::Mat captureImage(std::string cameraId, int cameraResolution);
   * <b>Input</b>: 
      * cameraId - selects the camera: "top", "bottom"
      * cameraResolution - sets the camera resolution: 3->4VGA,2->VGA,1->QVGA
   * <b>Output</b>: 
      * captured image or cv::Mat() if capture failed
   * <b>Description</b>: This function captures the frame from the robots camera. The resolution of the captured image is set to given cameraResolution. The color space is set to kBGRColorSpace.

| val |  res  | width | height |
|:---:|:-----:|:-----:|:------:|
|  0  | QQVGA |  160  |   120  |
|  1  |  QVGA |  320  |   240  |
|  2  |  VGA  |  640  |   480  |
|  3  |  4VGA |  1280 |   960  |


   * <b>Note</b>: Required by other functions that uses image from NAO camera.

-------
#### setCameraParams(int cameraId, int cameraParameterId, int newValue );	
   * <b>Input</b>:
      * int cameraId - Camera ID: 0-top, 1-bottom
      * int cameraParameterId - Camera Parameter ID, see <a href="http://doc.aldebaran.com/2-1/family/robots/video_robot.html#cameraparameter-mt9m114">Camera parameters</a>
   * <b>Input</b>:
      * int newValue - new parameter value
   * <b>Output</b>: success on setCameraParams request
   * <b>Description</b>: Modifies camera internal parameter.

-------
#### getTransform(std::string chainName, int space);
   * <b>Input</b>:
      * std::string chainName - Name of the item. Could be: any joint or chain or sensor (Use ALMotionProxy::getSensorNames() for the list of sensors supported on your robot).
   * <b>Input</b>:
      * int space - Task frame {FRAME_TORSO = 0, FRAME_WORLD = 1, FRAME_ROBOT = 2}.
   * <b>Output</b>: 
      * cv::Mat robotToCameraMatrix - Transposition matrix from one frame to another frame
   * <b>Description</b>: This function computes the transposition matrix from one frame to another (e.g. from camera frame to robot frame).

-------
#### qrCodeDetection(sensor_msgs::Image &image, zbar::ImageScanner &set_zbar, cv::Mat &robotToCameraMatrix);
   * <b>Input</b>:
      * sensor_msgs::Image &image - the RGB image
      * zbar::ImageScanner &set_zbar - a pointer to external function (e.g. in the ZBar library)
      * cv::Mat &robotToCameraMatrix - Transposition matrix from camera frame to robot frame
   * <b>Output</b>:
```
struct QRcodeDetection
{
   bool isQRcodeFound;// success if QR-code was found;
   int numberOfQRcodes;// number of detected QRcodes
   std::vector< cv::Mat > LandmarkInCameraCoordinate;//Transformation matrix from camera to Landmark
   std::vector< cv::Mat > LandmarkInRobotCoordinate;//Transformation matrix from camera to robot
   std::vector<std::string> QRmessage; //vector for messages from QRcodes
}
```
   * <b>Description</b>: Detects the QR-codes with the matrix computation and message decoding.

-------
#### openDoorDetection(std::vector<cv::Mat> &LandmarkInRobotCoordinate, std::vector<std::string> &QRmessage);
   * <b>Input</b>:
      * std::vector<cv::Mat> &LandmarkInRobotCoordinate - Matrix of QR-code in the robot frame
      * std::vector<std::string> &QRmessage - QR-code message
   * <b>Output</b>:
```
struct QRcodeHazardDetection
{
   bool isHazardFound;// success if hazard was found;
   std::vector<double> hazardPosition_x; // in robot coordinate system - x-axis is directed to the front
   std::vector<double> hazardPosition_y; // in robot coordinate system - y-axis is directed to the left
   std::vector<std::string> openedObject; //message from QRcode of an open object
}
```
   * <b>Description</b>: Detects the hazard of an open door, while using QR-codes.

-------
-------
### Navigation Functions
<!--
-------
#### moveTo(float x, float y, float theta);
   * <b>Input</b>:
      * x - x-element of the end position in reference to the start position [m]
      * y - y-element of the end position in reference to the start position [m]
      * theta - Angle of the end position in reference to the start position [rad]

   * <b>Description</b>: Move of an increment value.
-->
-------
#### moveVel(float x, float y, float theta);
   * <b>Input</b>:
      * x – velocity along X-axis. Use negative values for backward motion [m/s],
      * y – velocity along Y-axis. Use positive values to go to the left [m/s],
      * theta – velocity around Z-axis. Use negative values to turn clockwise [rad/s].

   * <b>Description</b>: Move to StandInit pose, then move with specified velocity. **This is a non blocking method.**

-------
#### moveHead(float yaw, float pitch);
   * <b>Input</b>:
      * yaw - Head end position in yaw direction [rad]
      * pitch -Head end position in pitch direction [rad]

   * <b>Description</b>: Move Nao head to new position. Stiffness of the Head chain is set automatically. **This is a blocking method.**

HeadYaw|HeadPitch Min|HeadPitch Max|HeadYaw|HeadPitch Min|HeadPitch Max
---    | ---         | ---         |---    | ---         | ---      
       |<b>(degrees)</b>|          |       |<b>(radians)</b>|       
 -119.52|-25.73|18.91|	-2.086017 |-0.449073|0.330041
-87.49|-18.91|11.46|-1.526988|-0.330041|0.200015
-62.45|-24.64|17.19|-1.089958|-0.430049|0.300022
-51.74|-27.50|18.91|-0.903033|-0.479965|0.330041
-43.32|-31.40|21.20|-0.756077|-0.548033|0.370010
-27.85|-38.50|24.18|-0.486074|-0.671951|0.422021
 0.0|-38.50|29.51| 0.000000|-0.671951|0.515047
 27.85|-38.50|24.18| 0.486074|-0.671951|0.422021
 43.32|-31.40|21.20| 0.756077|-0.548033|0.370010
 51.74|-27.50|18.91| 0.903033|-0.479965|0.330041
 62.45|-24.64|17.19| 1.089958|-0.430049|0.300022
 87.49|-18.91|11.46| 1.526988|-0.330041|0.200015
 119.52|-25.73|18.91| 2.086017|-0.449073|0.330041

-------
#### moveStop();
   * <b>Description</b>: Stop Nao move.

-------
#### moveJoint(string joint_name, float joint_angle);
   * <b>Input</b>:
      * joint_name - name of **joint**. Names are specified in **removeStiffness** section.<br>
                     **Example**: LHipRoll, LShoulderRoll, RWristYaw
      * joint_angle - desired angle [rad]
      
   * <b>Description</b>: Move Nao joint to specified angle. Stiffness of the joint is set automatically. **This is a blocking method.**

-------
#### removeStiffness(string joint_name);
   * <b>Input</b>:
      * joint_name - name of **joint**, **chain** or whole **Body**. Names are specified below.<br>
**Example**: LHipRoll, LShoulderRoll, Head(it's a chain of HeadYaw and HeadPitch), RArm, Body
   * <b>Description</b>: Remove joint, chain of joints or whole body stiffness.
   * <b>WORNING</b>: **Use method very carefully to prevent robot falling down**.

<dl>
<table border="1" class="docutils">
<colgroup>
<col width="13%" />
<col width="9%" />
<col width="18%" />
<col width="21%" />
<col width="21%" />
<col width="18%" />
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Body is ...</th>
<th class="head" colspan="5">Head + LArm + LLeg + RLeg + RArm</th>
</tr>
<tr class="row-even"><th class="head">The chain ...</th>
<th class="head">Head</th>
<th class="head">LArm</th>
<th class="head">LLeg</th>
<th class="head">RLeg</th>
<th class="head">RArm</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-odd"><td rowspan="6"><p class="first">involves  the</p>
<p class="last">joints ...</p>
</td>
<td>HeadYaw</td>
<td>LShoulderPitch</td>
<td>LHipYawPitch<sup>1</sup></td>
<td>RHipYawPitch<sup>1</sup></td>
<td>RShoulderPitch</td>
</tr>
<tr class="row-even"><td>HeadPitch</td>
<td>LShoulderRoll</td>
<td>LHipRoll</td>
<td>RHipRoll</td>
<td>RShoulderRoll</td>
</tr>
<tr class="row-odd"><td>&nbsp;</td>
<td>LElbowYaw</td>
<td>LHipPitch</td>
<td>RHipPitch</td>
<td>RElbowYaw</td>
</tr>
<tr class="row-even"><td>&nbsp;</td>
<td>LElbowRoll</td>
<td>LKneePitch</td>
<td>RKneePitch</td>
<td>RElbowRoll</td>
</tr>
<tr class="row-odd"><td>&nbsp;</td>
<td>LWristYaw</td>
<td>LAnklePitch</td>
<td>RAnklePitch</td>
<td>RWristYaw</td>
</tr>
<tr class="row-even"><td>&nbsp;</td>
<td>LHand</td>
<td>RAnkleRoll</td>
<td>LAnkleRoll</td>
<td>RHand</td>
</tr>
</tbody>
</table>
</dl>
**IMPORTANT!**<br>
<sup>**1**</sup> - LHipYawPitch and RHipYawPitch share the same motor so they move simultaneously and symmetrically. In case of conflicting orders, LHipYawPitch always takes the priority.

-------
#### takePredefinedPosture(string posture);
   * <b>Input</b>:
      * posture - name of a predefined posture. List of programmed postures can be found below.
   * <b>Description</b>: Move to a predefined posture. Stiffness of the whole body is set automatically. **This is a blocking method.**

<table border="1" class="docutils">
<colgroup>
<col width="33%" />
<col width="34%" />
<col width="33%" />
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Stand</th>
<th class="head">StandInit</th>
<th class="head">StandZero</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><img alt="posture_stand" class="img-inline" src="http://doc.aldebaran.com/1-14/_images/posture_stand.png" /></td>
<td><img alt="posture_standinit" class="img-inline" src="http://doc.aldebaran.com/1-14/_images/posture_standinit.png" /></td>
<td><img alt="posture_standzero" class="img-inline" src="http://doc.aldebaran.com/1-14/_images/posture_standzero.png" /></td>
</tr>
</tbody>
</table>
<table border="1" class="docutils">
<colgroup>
<col width="33%" />
<col width="33%" />
<col width="33%" />
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Crouch</th>
<th class="head">Sit</th>
<th class="head">SitRelax</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><img alt="posture_crouch" class="img-inline" src="http://doc.aldebaran.com/1-14/_images/posture_crouch.png" /></td>
<td><img alt="posture_sit" class="img-inline" src="http://doc.aldebaran.com/1-14/_images/posture_sit.png" /></td>
<td><img alt="posture_sitrelax" class="img-inline" src="http://doc.aldebaran.com/1-14/_images/posture_sitrelax.png" /></td>
</tr>
</tbody>
</table>
<table border="1" class="docutils">
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">LyingBelly</th>
<th class="head">LyingBack</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><img alt="posture_lyingbelly" class="img-inline" src="http://doc.aldebaran.com/1-14/_images/posture_lyingbelly.png" /></td>
<td><img alt="posture_lyingback" class="img-inline" src="http://doc.aldebaran.com/1-14/_images/posture_lyingback.png" /></td>
</tr>
</tbody>
</table>

-------
-------
### DA Status Functions

-------
#### DAInit (int argc, char ** argv)
   * <b>Input</b>:
      * argc – parameter needed for node initialization
      * argv – parameter required for node initialization

   * <b>Description</b>: Constructor of class which sends status from dynamic agent to core agent. Constructor after node initialization sends to core agent "Init" as an information of dynamic agent initialization.

#### sendDAStatus (std::string str)
   * <b>Input</b>:
      * str – a information of an actual dynamic agent status

   * <b>Description</b>: Sends to core agent an actual status of dynamic agent. It receives as a response to dynamic agent status a core agent status. It updates a class field called ca_status.


#### getCAStatus ()
   * <b>Description</b>: Returns the value of core agent status field called ca_status.

-----
[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-dynamic-agents) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Implementation-of-dynamic-agent)
