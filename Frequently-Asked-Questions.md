Question: Why is the VRChat SDK is complaining about Audio Clips with load type 'decompress on load' which do not have 'Load in Background' enabled.
Answer: There's audio sources from the Ragdoll system which have audio clips that need their settings changed. if you click the 'select' button next to the error it will highlight all of the audio sources in your hierarchy that are using clips that need to be fixed. Click on one of those audio sources then click on the AudioClip within with the Project tab visible, it should navigate to where the audio clip is located. Click on the clip and make sure 'Load in Background' is checked and hit 'apply'
Insert Picture here

Add more Questions here