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
storage|manually placing paper|geneve mechanism![240px-geneva_mechanism_6spoke_animation](https://user-images.githubusercontent.com/46211619/52909465-b7bfa800-32ae-11e9-9520-cb46b0285a97.gif)|automatic roller mechanism to add paper(e.g. printer)|-
cutting|blade cutting|scissor|laser cutting|-|-
cleaning|-|-|-|-
design input|remote control|manual|automated|-
movement(blades)|-|-|-|-
connectivity|wifi|bluetooth|-|-
coding platform|arduino|raspberry-pi|-|-





