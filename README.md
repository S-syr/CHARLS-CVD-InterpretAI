# CHARLS-CVD-InterpretAI
Reproduction of interpretable AI model for CVD risk prediction based on CHARLS public cohort
# CHARLS-CVD-InterpretAI
基于CHARLS公共队列，复现心血管疾病（CVD）风险预测的可解释AI模型，采用SHAP完成模型解释。

## 环境依赖
python==3.9
pandas
numpy
scikit-learn
shap
matplotlib

## 文件说明
- CVD_reproduce.ipynb：主复现代码
- figures/：存放ROC曲线、SHAP摘要图、SHAP依赖图等可视化结果

## 数据集说明
本仓库仅提供复现代码与结果图表。CHARLS原始调研数据需要在CHARLS官网提交申请后获取，本项目不存储原始数据。

## 运行说明
使用Jupyter Notebook 打开 ipynb文件，按单元格顺序依次运行即可复现模型训练、评估与可解释性分析结果。
