# **PROBLEM DEFINITION**
   Design a paper cutting machine which can cut predefined geometric shapes such as rectangular,triangular and square shape on a A4 sheets of paper (21 x 29.7 sq cm). It should be able to continuously work for atleast 3 hours with throughput of 1 design/minute. Machine should be portable (Weight of 3 kgs), cost should not exceed Rs 4000 and should be able to withstand vibrations. Machine should have provision to store multiple sheets of paper.The machine should be able to clean the remaining bits of paper and should indicate the user once the cutting operation is common.

 
# **BLACK BOX**
![screenshot 5](https://user-images.githubusercontent.com/46972111/52733822-b9a51500-2fe9-11e9-98f5-762b57ca0d33.png)

# **Functions** 

## **The main functions of the paper cutting machine are following**

1.To cut in predefined geometric shapes.

2.Indicate after cutting is finished.

3.clean the remaining bits of paper if required.


# User interaction System
### Storage
Steps|User Actions | system behavior|
-|-|-|
1||Indicate if paper rack is empty|
2|Load Paper||
3||Accept paper|
4||Store paper|

### Design Input
Steps|User Actions | system behavior|
-|-|-|
1|Give the design to the computer||
2||Accept design and generate code|
3||Upload the code|

### Cutting
Steps|User Actions | system behavior|
-|-|-|
1| Enter the required design||
2||Accepts the input|
3||Adjust the blade|
4||Paper is cut in required design|

### Cleaning
Steps|User Actions | system behavior|
-|-|-|
1||Indicates that paper is cut|
2|Input if cleaning is required||
3||Accepts the input|
4||Cleans the remaining bits of paper|
# **FUNCTIONAL TREE**
![screenshot 10](https://user-images.githubusercontent.com/46972111/52736550-1d324100-2ff0-11e9-80db-0820b357729a.png)



# **GLASS BOX REPRESENTATION**
![screenshot 8](https://user-images.githubusercontent.com/46972111/52734269-c0805780-2fea-11e9-8ff5-26c50748b2e6.png)


###  MORPHOLOGICAL CHART**

FUNCTIONS | MEAN 1 | MEAN 2 | MEAN 3 | MEAN 4
-|-|-|-|-
indication|beep sound![beep](https://user-images.githubusercontent.com/46211619/52909323-f5233600-32ac-11e9-88f8-dca31d52e5ac.jpg)|bulb glowing![led bulb](https://user-images.githubusercontent.com/46211619/52909343-53e8af80-32ad-11e9-9dcc-ae0709c56206.jpg)|message on screen![message](https://user-images.githubusercontent.com/46211619/52909380-a6c26700-32ad-11e9-8dee-dfa9f51f453a.jpg)|-
storage|manually placing paper|geneve mechanism to add paper periodically![240px-geneva_mechanism_6spoke_animation](https://user-images.githubusercontent.com/46211619/52909465-b7bfa800-32ae-11e9-9520-cb46b0285a97.gif)|automatic roller mechanism to add paper(e.g. printer)|-
cutting| rotary blade cutting![415zayl9qpl _sx450_](https://user-images.githubusercontent.com/46211619/52909792-13d8fb00-32b4-11e9-905a-83f9206beb64.jpg)|scissor![download 1](https://user-images.githubusercontent.com/46211619/52909824-631f2b80-32b4-11e9-8a2f-8127d6d99bbf.jpg)|laser cutting![laser cutter](https://user-images.githubusercontent.com/46211619/52909720-16872080-32b3-11e9-8419-38fe2c5c4c89.jpg)|hand held blade cutting![2015-blades-hand-held-paper-cutter-chrome-original-imafa5fgkymbg7bs](https://user-images.githubusercontent.com/46211619/52909793-14719180-32b4-11e9-97bb-96adfc8776dc.jpeg)|-
cleaning|Air-blower![spt500-stanley-original-imaejfe5ksbzkdqn](https://user-images.githubusercontent.com/46211619/52909913-a0d08400-32b5-11e9-8ca4-cccf3140e6df.jpeg)|-|-|-
design input|remote control|manual|pre-programmed/automated|-
movement(blades)|-|-|-|-
connectivity|wifi|bluetooth|-|-
coding platform|arduino![arduino](https://user-images.githubusercontent.com/46211619/52909911-9f9f5700-32b5-11e9-9cac-7f3e233ca5c5.jpg)|raspberry-pi![450px-raspberry_pi_3_b _ 39906369025](https://user-images.githubusercontent.com/46211619/52909923-e1c89880-32b5-11e9-99ae-576d29e17e54.png)|-|-

#   CONCEPT DESIGN

design no. 1

![kardiguddi](https://user-images.githubusercontent.com/46211619/52922565-12591280-3348-11e9-8dcd-e044f0db32ab.jpeg)

design no.2

![louis paul](https://user-images.githubusercontent.com/46211619/52922566-12591280-3348-11e9-915d-21e22f5b5de1.jpeg)

design no. 3
![rajnish](https://user-images.githubusercontent.com/46211619/52922567-12f1a900-3348-11e9-9093-292df367ee3f.jpeg)


design no. 4
TOP VIEW
![whatsapp image 2019-02-18 at 12 04 33 am 1](https://user-images.githubusercontent.com/46211619/52922570-138a3f80-3348-11e9-8d77-498009cdc034.jpeg)
SIDE VIEW
![whatsapp image 2019-02-18 at 12 04 33 am](https://user-images.githubusercontent.com/46211619/52922571-138a3f80-3348-11e9-80eb-ad3092d020aa.jpeg)


