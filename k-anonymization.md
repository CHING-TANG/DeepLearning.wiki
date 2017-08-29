有k-1個跟我一樣，被辨識出的機率只有1/K

1. **Suppression:** In this method, certain values of the attributes are replaced by an asterisk '*'. All or some values of a column may be replaced by '*'. In the anonymized table below, we have replaced all the values in the 'Name' attribute and all the values in the 'Religion' attribute with a '*'.
 
2. **Generalization:** In this method, individual values of attributes are replaced by with a broader category. For example, the value '19' of the attribute 'Age' may be replaced by ' ≤ 20', the value '23' by '20 < Age ≤ 30' , etc.

![k-anonymization_01](https://github.com/CHING-TANG/DeepLearning/wiki/image\k-anonymization_01.PNG)
![k-anonymization_02](https://github.com/CHING-TANG/DeepLearning/wiki/image\k-anonymization_02.PNG)