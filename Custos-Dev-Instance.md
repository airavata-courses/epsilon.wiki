_This is all we've tried till now: Multiple tries to set up Rancher. Finally installing Rancher after a few days. Using Rancher to deploy Kubernetes Cluster. Facing Networking Issues. Switching to BareMetal Kubernetes Cluster Deployment. Now JS2 has networking issues. So now we will try to use the dev instance of Custos and pray that it works!_

> Thanks to Isuru for helping us with this. 

Steps:
1) Go to [Custos Dev](https://dev.portal.usecustos.org/)
2) Follow the steps [here](https://cwiki.apache.org/confluence/display/CUSTOS/Tenant+Creation)
3) Next wait for your Tenant request to be approved. You will need the following information from the Custos console.
   * custos_client_id
   * custos_client_sec
   * admin_user_name
   * admin_password
4) We have referred to the Python NoteBook provided by Isuru which can be found [here](https://colab.research.google.com/drive/1omnJwAiZiVY1JsMJEbHWUR2j7iP-PfxI#scrollTo=QocMnf3W7gLz)
5) Change the above-mentioned variables in the code and run each cell to test functioning. 
6) We created a python client using FastAPI to create APIs for each functionality provided in the notebook. [Link to Next Article](https://github.com/airavata-courses/epsilon/wiki/Python-Client-for-Custos)
7) Next we created a Load Testing plan on JMeter and tested it for a range of users. Test Results can be found [here](https://github.com/airavata-courses/epsilon/wiki/Custos-Load-Testing-Results).

[Back](https://github.com/airavata-courses/epsilon/wiki/Project-4)
