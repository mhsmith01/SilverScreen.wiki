ACT I:  
Importing assets include creating a working sample that is low quality but easier for computing to actively process while editing.  Video files can be so large that replicating them to servers can be a lengthy process especially in cases where their is low bandwidth internet.  These and other larger files will be handled differently then small files to better enable prompt editing. Both native tools and web client can be used to facilitate importing. 
  
STORY (Large file)  
In the case of a local machine the file will be copied to the project repository while also building the working sample, priority on sample area that is trying to be accessed.  
In the case of a remote machine, the file will be chunked and sent piece by piece over the network to be reassembled on the servers project repository.  Priority to chunks related the sample area to what's being accessed is given highest priority and sampling is created as chunks are reassembled.  
  
STORY (Stream)  
All video is recorded from the stream while also generating the lower quality sample for editing, allowing for editing while stream is still ongoing  
  
Importing tools would include SilverScreen python scripts for doing work like applying effects, transitions, audio etc.  
The servers can be configured and managed to replicate assets and tools, prefetching sampling and multicasting the transmission of large file chunks
  
  
ACT II:
As a web client, accessing and working with a server on the current project with assets added by ACT I, apply editing to the assets with a preview set.  Server will provide a sample video stream that previews the results of editing.  The editing is separated into a session working on a scene and provide collaborative controls to the session.  Otherwise scene work is isolated and must be merged with pre-existing scene work if their are conflicts. Single frame full renders and high quality audio samples can be created to validate expected application of effects.  
  
STORY (Creating a video for Upload):
As sampling is building out the editor can begin to work with the sample to edit and create the resulting video with effects and audio.

STORY (Creating a video for Livestream):
Can automatically apply effects and output the editing with minimum to maximum manual controls to apply censoring, video clips, audio bits, etc. [Control Booth]  
  
ACT III:  
Send work to the server swarm to build and encode the final video product to be packaged or streamed out.  

