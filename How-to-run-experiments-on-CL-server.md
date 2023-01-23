1. log in to server: *ssh username@cl.indiana.edu*

2. create a virtual environment (optional, but recommend) 

2.1 create the env: *virtualenv -p python3 ENVNAME*

2.2 activate the env: *source ENVNAME/bin/activate*

PS: This could be a bit different in supercomputer

3. install scikitlearn: *pip3 install sklearn*

4. upload files (training data and scripts)

5. run python scripts *nohup python your_script.py*