## Lesson Plan11: Apache Spark Streaming

### 1. Spark Streaming using Log File Generator:

Take a text file to generate log files.

![image](https://user-images.githubusercontent.com/60225428/114811443-bcd7ef00-9d73-11eb-91a8-e138c7548f3d.png)

create the log folder in the current path where the sourcecode is present. Then run file.py file. This program will create log files in the log folder created. Here it creates 30 log files one after the other with a time interval of 5 seconds and the content from the file lorem.txt is stored in these log files.

![image](https://user-images.githubusercontent.com/60225428/114811717-425b9f00-9d74-11eb-95ea-2dbd94f7294b.png)

![image](https://user-images.githubusercontent.com/60225428/114811832-70d97a00-9d74-11eb-98c5-44d2239d02ab.png)

Simultaneously run the streaming.py file which takes the generated log files and performs word count on the log file created by splitting each line with delimiter space and then map with each word with 1 and uses the reduce by key to count the words.

![image](https://user-images.githubusercontent.com/60225428/114812034-d62d6b00-9d74-11eb-848e-a97300b889d4.png)

<b> Example: </b>

Say if the line is

hi this is shiva hi

Then the output at the mapper is

(hi,1) (this,1) (is,1) (shiva,1) (hi,1)

Then the output at the reducer is

(hi,2) (this,1) (is,1) (shiva,1)

Output after streaming looks like

![image](https://user-images.githubusercontent.com/60225428/114812319-5b188480-9d75-11eb-99ed-cd3a18511060.png)

### 2. Spark Streaming for TCP Socket:

<b> Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket </b>

Install netcat package from the link provided and nc would be password while extracting. https://joncraton.org/files/nc111nt.zip

![image](https://user-images.githubusercontent.com/60225428/114812462-a92d8800-9d75-11eb-89ce-34189d09f8f6.png)

Put all the files extracted into a folder and set path in system variables

![image](https://user-images.githubusercontent.com/60225428/114812528-d5490900-9d75-11eb-949d-e5b266dd70b1.png)

Now open the command prompt and type nc -l -p 8090 ( the port number can be any port of our choice)

![image](https://user-images.githubusercontent.com/60225428/114813154-1beb3300-9d77-11eb-8221-87c121a68933.png)

We are creating streaming context with 2 threads with batch interval of 5. A DStream is created which connects to hostname:port number. Each line is divided into words and then word count is performed in each batch and the corresponding output is returned. Execute wordcount.py and then simultaneously in the command prompt we should run the command "nc -l -p port number" and then provide the input. Now the word count will be performed on the input which we entered and the corresponding output will be displayed.

Mention the same port number in the wordcount.py. Inside the file please provide the path of the spark home. Install the findspark using pip install findspark or using auto import.

![image](https://user-images.githubusercontent.com/60225428/114813198-3ae9c500-9d77-11eb-8b57-cb3bd9cffc5e.png)

output is generated after mapping and reducing phase.

![image](https://user-images.githubusercontent.com/60225428/114813298-73899e80-9d77-11eb-9275-177037b10aa8.png)

### 3. Spark Streaming for Character Frequency using TCP Socket:

We are creating streaming context with 2 threads with batch interval of 5. A DStream is created which connects to hostname:port number. Each line is divided into words and then word count is performed in each batch and the corresponding output is returned. Execute wordcount.py and then simultaneously in the command prompt we should run the command "nc -l -p port number" and then provide the input. Now the word count will be performed on the input which we entered and the corresponding output will be displayed.

![image](https://user-images.githubusercontent.com/60225428/114813922-b13af700-9d78-11eb-8236-c4f7db5336a5.png)

![image](https://user-images.githubusercontent.com/60225428/114813954-c6178a80-9d78-11eb-955c-6a6e8a90904d.png)

Here data that is given as the input in the command prompt is splitted into lines which will again be split into words separated by space. Now each word will be mapped with its length and the reducer groups each group of words with the same length and gives the output.

<b> Example: </b>

If the input is

hi i am shiva

The output at the mapper is

(2,hi) //here is 2 the length of the word hi (1,i) (2,am) (5,shiva)

The output at the reducer is

(2, hi,am) //here hi and am has the same length (1,i) (5,shiva)

Output looks like

![image](https://user-images.githubusercontent.com/60225428/114814026-ee9f8480-9d78-11eb-9cc6-6357ee1277fb.png)

![image](https://user-images.githubusercontent.com/60225428/114814064-0414ae80-9d79-11eb-8c78-78f806b560d0.png)