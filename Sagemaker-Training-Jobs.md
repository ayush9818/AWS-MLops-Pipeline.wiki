### **Parameters Description for Job Config** :

> * bucket_name : name of the s3 bucket which is used in the pipeline
> * aws_role : Sagemaker Execution role ARN or custom created Role ARN
> * ecr_image_uri : Training Image ECR URI
> * instance_count : number of instances to be used in model training
> * instance_type : GPU or CPU machine type to be used. For eg. ml.m4.xlarge, ml.p3.2xlarge
> * data_dir : local directory where config.json is present which is to be used as training config for model training. [Link](https://github.com/ayush9818/AWS-MLops-Pipeline/blob/main/data/config.json)
> * base_job_name : name of the training job
> * job_dir : relative s3 directory where all the jobs needed to be created
----
### **Parameters Description for Train Config** :

### data_config
> * input_dataset_path : relative s3 path of output.manifest file generated after completing labelling job
> * split_dict : dictionary representing train and validation split. For eg : {'train' : 0.7, 'valid' : 0.3}
> * dataset_save_dir : container directory in which dataset will be saved. Can keep this constant as mentioned in sample config.
> * yaml_file_path : yolo yaml file path for model training inside container. Can keep this constant as mentioned in sample config.
> * model_dir : container directory in which final model will be saved. Can keep this constant as mentioned in sample config.

### aws_config
> * bucket_name : name of the s3 bucket used in the pipeline

### model_config
> * model : name of the pre-trained weights file. For eg : yolov8n.pt
> * data : can keep empty. It will be overwritten with yaml_file_path from data_config
> * epochs : Number of epochs for which model is to be trained
> * batch : batch_size to be used
> * imgsz : image size used for model training 

More training parameters can be found at [Link](https://docs.ultralytics.com/cfg/) under Training Section.

### deploy_config
> * deploy_dir : relative s3 directory where the trained model artifact should be uploaded
> * model_name : Name of the model artifact (tar.gz file which is created for inference purposes)

### inference_config
> * weights : can be kept empty. Will be filled during model training with name of the weight file
> * iou : NMS IOU value which shall be used during inference. 
> * augment : Flag to enable run time augmentation
More inference parameters can be found at [Link](https://docs.ultralytics.com/cfg/) under Inference Section.


## Files Description

* training/train.py : entrypoint for the Docker Container and kind of pipeline controller for whole training pipeline. 
   * Call data preparation scripts (training/prepare_dataset.py) and prepare the data in Yolov8 format.
   * After data preparation step, invokes training of Yolov8 model
   * After training is done, prepare the model artifacts and deploy them on s3

* training/prepare_dataset.py : master scrip to perform all data-preparation operations for yolov8 model training
  * downloading images on the instance
  * Splitting the dataset into train and valid 
  * Converting the sagemaker annotations into yolo acceptable annotations
  * Prepare annotation files for yolov8 in .txt format 
  * Prepare a master dataset yaml file which contain all training data info and label info

* training/dockerd-entrypoint.py : This script is invoked when docker run <image_name> train command is invoked by sagemaker. In turn, this script calls the train.py file which is described above.

* create_training_jobs.py : This file contains the AWS_Job_Scheduler class. This class basically creates an on-demand training job on Sagemaker. This class basically performs two things : 
  * upload the relevant config files on s3 which contains dataset info, training params info etc. These files will be downloaded in the training instance for model training
  * Once the data is uploaded, it will create a Sagemaker Estimator class and create a training job on S3.


