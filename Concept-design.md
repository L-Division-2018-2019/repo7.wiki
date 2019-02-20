# **PROBLEM DEFINITION**
   Design a paper cutting machine which can cut predefined geometric shapes such as rectangular, and square shape on a A4 sheets of paper (21 x 29.7 sq cm). It should be able to continuously work for atleast 3 hours with throughput of 1 design/minute. Machine should be portable (Weight of 3 kgs), cost should not exceed Rs 4000 and should be able to withstand vibrations. Machine should have provision to store multiple sheets of paper.The machine should be able to clean the remaining bits of paper and should indicate the user once the cutting operation is common.

 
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
1|Give the design to the console||
2||Accept the design input|
3|||

### Cutting
Steps|User Actions | system behavior|
-|-|-|
1| -||
2||Accepts the input|
3||Adjust the blade|
4||Paper is cut in required design|
5||Indicates that paper is cut|
### Cleaning
Steps|User Actions | system behavior|
-|-|-|
1||Lift the blade|
2|Remove the design||
3||Remove the waste paper|

# **FUNCTIONAL TREE**
![screenshot 10](https://user-images.githubusercontent.com/46972111/52736550-1d324100-2ff0-11e9-80db-0820b357729a.png)



# **GLASS BOX REPRESENTATION**
![screenshot 8](https://user-images.githubusercontent.com/46972111/52734269-c0805780-2fea-11e9-8ff5-26c50748b2e6.png)


###  MORPHOLOGICAL CHART**

FUNCTIONS | MEAN 1 | MEAN 2 | MEAN 3 | MEAN 4
-|-|-|-|-
indication|beep sound![beep](https://user-images.githubusercontent.com/46211619/52909323-f5233600-32ac-11e9-88f8-dca31d52e5ac.jpg)=150x150|bulb glowing![led bulb](https://user-images.githubusercontent.com/46211619/52909343-53e8af80-32ad-11e9-9dcc-ae0709c56206.jpg)150x150|message on screen![message](https://user-images.githubusercontent.com/46211619/52909380-a6c26700-32ad-11e9-8dee-dfa9f51f453a.jpg)150x150|-
storage|manually placing paper|geneve mechanism to add paper periodically![240px-geneva_mechanism_6spoke_animation](https://user-images.githubusercontent.com/46211619/52909465-b7bfa800-32ae-11e9-9520-cb46b0285a97.gif)150x150|automatic roller mechanism to add paper(e.g. printer)|suction cups
cutting| rotary blade cutting![415zayl9qpl _sx450_](https://user-images.githubusercontent.com/46211619/52909792-13d8fb00-32b4-11e9-905a-83f9206beb64.jpg)150x150|scissor![download 1](https://user-images.githubusercontent.com/46211619/52909824-631f2b80-32b4-11e9-8a2f-8127d6d99bbf.jpg)|laser cutting![laser cutter](https://user-images.githubusercontent.com/46211619/52909720-16872080-32b3-11e9-8419-38fe2c5c4c89.jpg)|hand held blade cutting![2015-blades-hand-held-paper-cutter-chrome-original-imafa5fgkymbg7bs](https://user-images.githubusercontent.com/46211619/52909793-14719180-32b4-11e9-97bb-96adfc8776dc.jpeg)|-
cleaning|Air-blower![spt500-stanley-original-imaejfe5ksbzkdqn](https://user-images.githubusercontent.com/46211619/52909913-a0d08400-32b5-11e9-8ca4-cccf3140e6df.jpeg)|-|-|-
design input|remote control|manual|pre-programmed/automated|-
connectivity|wifi|bluetooth|wired|Rf-module

#   CONCEPT DESIGN



