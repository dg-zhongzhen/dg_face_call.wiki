# Guidelines
 __151__ 服务器上的是跟blur相关的模型和数据  
 __152__ 服务器上的是跟人脸属性相关的模型和数据
## 关于模型  
 实习期间主要用的model的是左博给的Google Half。以下提到的所有文件名中包含google_half的都是这同一个model。但据刘灏说，这个Google Half有点问题，因为最后只有一层fc层，卷积层的深度从128骤降到20，再降到fc层的分类个数，这样会丢失很多信息。  
 之前对模型结构一直没有什么研究，就一直拿着这个model在做。。。

# 151服务器  
## 模型 
 blur的模型比较简单，模型都放在/home/zhongzhen/caffe/models下，主要做的实验就是用google half代替原有的Lenet。以下几个模型目录是针对不同数据分别做的对比实验。
 - google_half_blur 用原始的for_operation/blur/下的7K数据做的实验  
 - google_half_blur_aug 对以上的7K数据做了数据增强（crop和flip），效果无明显提升  
 - google_half_blur_gen gen是generate的缩写，表示当送标数据中负样本（清晰图片）不足时，用LeNet模型阈值<0.2产生的负样本  
 - google_half_blur_tag tag表示当送标数据中负样本（清晰图片）不足时，用第一次标注失败（正样本非常少）返回的数据补充作负样本  

 最后两个模型的实验结果对比详见我的[第13周周报](https://tower.im/members/a5fe0299764c491da1e9c5d57abd6fb8/weekly_reports/?start_at=2017-03-27)  
 
## 数据
### [第13周周报](https://tower.im/members/a5fe0299764c491da1e9c5d57abd6fb8/weekly_reports/?start_at=2017-03-27)中使用的数据
在/home/zhongzhen/dataset/face/blur_0324/里，0324是创建这个文件夹的日期。其中gen_name.txt对应的模型是google_half_blur_gen，gen_tag.txt对应的模型是google_half_blur_tag

### 送标数据情况  
* 我接手这个任务后，Blur数据总共送标了3次。第一次送标失败（因为原始数据是align过后的人脸，且标注标准过于严格），返回的数据中正样本（模糊图片）较少。由于标注标准过于严格，且数据源domain不明，所以个人建议放弃这批数据。
* 第二次送标了3.3w重庆数据(chongqing_0308)和2.3w的libraf数据，返回的正样本（模糊图片）非常多。整理过后的name list在/home/zhongzhen/dataset/face/blur_cross_domain/下
    - name_chongqing_0308.txt 重庆数据，正负样本的name list和label
    - name_libraf_0315.txt libraf数据，正负样本的name list和label
    - name.txt 以上两个name list的和
* 第三次送标了9w的重庆数据(chongqing_0313)，作为负样本的补充。就是海报人脸过多的那批。暂时还没有返回？路径是/home/zhongzhen/dataset/raw/chongqing_0313/data/0309_sample15w_align/，对应4月6日我发给你的标题为blur 9w的送标邮件  
blur目前的数据统计在我的[第15周周报](https://tower.im/members/a5fe0299764c491da1e9c5d57abd6fb8/weekly_reports/?start_at=2017-04-10)


### 原始数据情况
原始数据在/home/zhongzhen/dataset/raw下，都是从秦诚198服务器上拷下来的，其中的4个文件夹是有用的（有个align好像是zhaoxin建的？），里面分别有3个domain的数据  
* chongqing_0308/ 221w的重庆原始数据
* chongqing_0313/data/ 这下面有2个文件夹（因为从秦诚198上拷下来时就是这个目录结构）有数据
    - old/ 53w
    - 0309/ 183w
* libraf_0315/ 21w的libraf数据
* dgface_fil/ 这个文件夹下又有跟上面3个同名的文件夹，是将上面3个domain的数据用dgface过滤（fil就是filter的意思）后的图片数据。过滤的时候没有把所有原始图片都过滤，都是得到所需图片数量时就把程序停了  


# 152服务器
人脸属性的任务已经交给了刘灏，数据和模型都已经交代给了他，模型跟blur一样用的也是左博给的google_half，我这里就简单介绍下有价值的代码  
## 人脸属性模型相关代码
我离开前最后train的模型在/home/zhongzhen/caffe/models/attrjoin_google_half_web/ 这个目录底下。将性别，年龄，是否戴眼镜3个属性合起来一起训练，数据集是web数据集
* data_generator.py 对3个属性做了数据平衡
* age_loss.py 手写了L1 loss
## 评测和其他代码
* /home/zhongzhen/caffe/python/find_blur.py 用现有模型以某一阈值筛选blur图片  
* /home/zhongzhen/caffe/python/age_predict.py 评测一个年龄模型，画出我[第12周周报](https://tower.im/members/a5fe0299764c491da1e9c5d57abd6fb8/weekly_reports/?start_at=2017-03-20)里的stakced bar图，横轴是年龄误差，纵轴是百分比
* /home/zhongzhen/dl_toolkits/python/log_loss.py 根据caffe的log画出loss下降的趋势和对比，观察overfitting的情况（刘灏用的DIGITS也有类似功能），这个代码已经push到了github.com/xzblueofsky/dl_toolkits的zhongzhen这个branch里



