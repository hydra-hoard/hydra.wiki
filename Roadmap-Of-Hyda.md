## Nomenclature

#### **Peer**
A peer is the most basic member in the Hydra Network. Each peer is a **seperate machine**. This peer has a unique **id**, and has two capabilities. 
1. __Downloading__ a dataset
2. __Uploading__ to a dataset.

####  **Tracker**
A tracker is a peer that stores all the _information_ to download a dataset. This _information_ includes meta data on the files of the dataset and the location of peers which have these files. The tracker will give useful information like the current size of the dataset among other metrics specific to that dataset. A tracker is **replicated** around the Hydra Network, popularly known as the _multi tracker_ approach.


## Roadmap

### Creating the Kademlia DHT to get information about a dataset.

- [x] Creating the Persistant Data Structure 
- [ ] Adding the functionality of the DHT, *Finding* and *Saving* Peers in DHT

### Creating the Tracker 

The tracker for a dataset stores 2 items as of now:

1. File Id.
2. All the Peers that host that file.

The Roadmap of the Tracker is as follows:

- [ ] Storing dataset information in a persistant database , we have chosen MongoDB as our DB of choice.
- [ ] The **Update Dataset** functionality. Supports adding/deleting to the dataset.
- [ ] The **Download Dataset** Functionality
- [ ] Replication of trackers. This includes maintainig the number of replicas if one tracker goes down. Some 
     variant of Paxos/Raft will be used. Not set in stone as yet.

**Note**: This part is a bit hazy,we don't have an exact clarity on how to go on about this.

### Reward System

The intention of the reward system is to reward users for being good members of Hydra. 
Being a good member includes 

1. Contributing high quality files to a dataset.
2. Seed a dataset frequently.
3. Grading files of some dataset on their quality. ( Along the lines of a decentralised Mechannical Turk)

Users are incentivised to earn these __points__ because of the following:

1. __Points__ decide how much data you can download.

The exact structure of how  **points** relate to _file size_ is yet to be finalised.

## Directory to Look up Datasets

- [ ] A simple website that keeps track of locations of each dataset along wth dataset description.
- [ ] Updation of this website data
 
### Security in the Network.

**Need help on this**
Making the system secure so that the data passing through it is not malicious or fake.
The data can be **malicious** in the form of

1. Sending copies of the same image again and again.
2. Sending in an unfair amount of points , that create an unfair imbalance in the Hydra network.
3. Sending a file that is not relevant to the dataset.

We can make sure that the file is **non malicious** through these approaches:

1. A majority of users have voted positively on the integrity of the file.
2. Using a hash based approach using image features from a pretrained Imagenet convolutional network and use a similarity metric to decide if file is malicious.

**Note**: This part is a bit hazy,we don't have an exact clarity on how to go on about this.

State of the art encryption techniques will need to be looked at along with possibily a trust based system that could be similiar to how a blockchain operates. 

The details have not been sketched out for this as yet.

### Training Models on this network

Millions of our mobile phones have GPU's on them, a high majority of computers have GPU's on them. Recent advancements in distributed training have yielded massive benefits in training time. One can train the Imagenet in a matter of 4 minutes now [here](https://arxiv.org/abs/1807.11205) . 

Lot of people don't have access to a single GPU let alone 2084 used in the experiment mentioned above. But with the growing ubiquitousness of GPU's in our daily devices, there is an opportunity here.

Imagine a system that collects and orders data in a structured way and at the same time provides a framework to train deep learning models in a __highly scalable__ fashion. This is a virtuos cycle in the sense that you can only train once you have some points and these points are awarded by a system that rewards high quality data creation.

##### Roadmap for Training

- [ ] Deciding the subset of machines to select to train a particular dataset on.
- [ ] Communication between these machines to train a model. (ML Model Weights updation policy)

**Need help on this**