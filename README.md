# DS512

# AI Job Trend
โครงการวิเคราะห์ข้อมูลและการสร้างโมเดล Machine Learning

## 1. บทนำ (Introduction)
ในปัจจุบันปัญญาประดิษฐ์ (AI) กำลังมีบทบาทสำคัญมากขึ้นเรื่อยๆในสังคมการทำงานและการดำเนินการด้านธุรกิจโดยเฉพาะการนำ AI มาประยุกต์ใช้ในการปฏิบัติงาน ซึ่งสามารถที่จะช่วยในการลดระยะเวลาในการทำงาน เพิ่มประสิทธิภาพในการทำงานและช่วยลดต้นทุนด้านแรงงานในองค์กรได้ ดังนั้นองค์กรจึงจำเป็นต้องมีข้อมูลและเครื่องมือช่วยวิเคราะห์เพื่อประเมินความเป็นไปได้ในการนำ AI มาใช้ทดแทนแรงงานในแต่ละตำแหน่งงานอย่างเหมาะสม

## 2. วัตถุประสงค์ (Objectives)
SMART Objectives: ในมุมมองของผู้บริหารต้องการวิเคราะห์ลักษณะของตำแหน่งงาน (เช่น Job Status, AI Exposure (%), Remote Work Ratio (%), Experience Required (Years), Education Level) ที่จะสามารถใช้ AI ทำงานแทนได้ ซึ่งจะวิเคราะห์จากความสัมพันธ์ของลักษณะของตำแหน่งงานที่มีต่อค่า AI Automation Risk (%) เพื่อนำมาใช้เป็นเกณฑ์ในการเลือกนำ AI มาใช้แทนที่แรงงานในบางตำแหน่งและลดต้นทุนด้านแรงงานโดยดำเนินการให้แล้วเสร็จภายใน 3 เดือน
- S : การวิเคราะห์ความสัมพันธ์ของลักษณะของตำแหน่งงานที่มีต่อค่า AI Automation Risk (%)
- M : ค่าความสัมพันธ์ของลักษณะของตำแหน่งงานที่มีต่อค่า AI Automation Risk (%)
- A : การวิเคราะห์ข้อมูลจาก Dataset ที่มีข้อมูลเพียงพอ
- R : ผลการวิเคราะห์ช่วยสนับสนุนการตัดสินใจของผู้บริหารเกี่ยวกับการเลือกนำ AI มาใช้แทนที่แรงงานในบางตำแหน่งเพื่อลดต้นทุนด้านแรงงานในองค์กร
- T : กำหนดระยะเวลาดำเนินการให้แล้วเสร็จภายใน 3 เดือน

## 3. คำถามและสมมติฐาน (Questions & Hypothesis)
**คำถาม (Questions)**
- ตำแหน่งงานที่มี Job Status แตกต่างกัน มีค่าเฉลี่ย AI Automation Risk (%) แตกต่างกันหรือไม่ และกลุ่มใดมีค่าเฉลี่ยสูงที่สุด?
- AI Exposure (%) มีความสัมพันธ์กับ AI Automation Risk (%) ในทิศทางใด และมีความสัมพันธ์มากน้อยเพียงใด? 
- Remote Work Ratio (%) มีความสัมพันธ์กับ AI Automation Risk (%) ในทิศทางใด และมีความสัมพันธ์มากน้อยเพียงใด?
- ตำแหน่งงานที่ Experience Required (Years) แตกต่างกัน มีค่าเฉลี่ย AI Automation Risk (%) แตกต่างกันอย่างไร และตำแหน่งงานที่ต้องการประสบการณ์น้อยมีค่าเฉลี่ยความเสี่ยงสูงกว่าหรือไม่?
- ตำแหน่งงานที่ต้องการ Education Level แตกต่างกัน มีค่าเฉลี่ย AI Automation Risk (%) แตกต่างกันหรือไม่ และระดับใดมีค่าเฉลี่ยสูงที่สุด?

**สมมติฐาน (Hypothesis)**
Job Status, AI Exposure (%), Remote Work Ratio (%), Experience Required (Years), Education Level เป็นปัจจัยที่มีความสัมพันธ์ต่อค่า AI Automation Risk (%) และสามารถนำมาใช้เป็นเกณฑ์ในการเลือกนำ AI มาใช้แทนที่แรงงานในบางตำแหน่งได้

## 4. แหล่งที่มาของข้อมูล (Data Source)
**Dataset 1**
- Dataset Name: AI Impact on Job Market: (2024–2030)
- Source: Kaggle
- Dataset สำหรับวิเคราะห์ข้อมูล AI Automation Risk (%)
- Link: [here](https://www.kaggle.com/datasets/sahilislam007/ai-impact-on-job-market-20242030/data)

**Dataset 2**
- Dataset Name: The Anthropic Economic Index
- Source: Hugging Face
- Dataset สำหรับจัดเตรียมข้อมูล AI Exposure (%)
- Link: [here](https://huggingface.co/datasets/Anthropic/EconomicIndex)

## 5.Data Dictionary
|ชื่อคอลัมน์ (Column Name)|คำอธิบาย (Description)|ประเภทข้อมูล (Data Type)|ค่าที่เป็นไปได้ (Values)|
|--|--|--|--|
|Job Title|ชื่อตำแหน่งงาน|Categorical|Example : Data Scientist, Electrical engineer|
|Industry|ประเภทอุตสาหกรรมของตำแหน่งงาน|Categorical|• Manufacturing<br>• Finance<br>• Healthcare<br>• Education<br>• Entertainment<br>• Transportation<br>• IT<br>• Retail|
|Job Status|สถานะความต้องการของตำแหน่งงาน|Categorical|• Increasing<br>• Unchanged<br>• Decreasing|
|AI Impact Level|ระดับผลกระทบของ AI ที่มีต่อตำแหน่งงาน|Categorical|• High<br>• Moderate<br>• Low|
|Median Salary (USD)|ค่ามัธยฐานของเงินเดือนสำหรับตำแหน่งงาน|Float|30007.31 - 149993.41|
|Required Education|การศึกษาที่ตำแหน่งงานต้องการ|Categorical|• High School<br>• Associate Degree<br>• Bachelor's Degree<br>• Master's Degree<br>• PhD|
|Experience Required (Years)|จำนวนปีประสบการณ์ทำงานที่ต้องการ|Integer|0 - 20|
|Job Openings (2024)|จำนวนตำแหน่งงานที่เปิดรับในปี 2024|Integer|100 - 9999|
|Projected Openings (2030)|จำนวนตำแหน่งงานที่คาดว่าจะเปิดรับในปี 2030|Integer|100 - 9999|
|Remote Work Ratio (%)|สัดส่วนของงานที่สามารถทำงานแบบ Remote ได้|Float|0.01 - 99.99|
|Automation Risk (%)|เปอร์เซ็นต์ความเสี่ยงที่งานจะถูกระบบอัตโนมัติหรือ AI เข้ามาทดแทน|Float|0.03 - 99.98|
|Location|ประเทศที่ตั้งของตำแหน่งงาน|Categorical|• Australia<br>• Brazil<br>• Canada<br>• China<br>• Germany<br>• India<br>• UK<br>• USA|
|Gender Diversity (%)|สัดส่วนความหลากหลายทางเพศของบุคลากรในตำแหน่งงาน|Float|20.03 - 79.98|
|AI Exposure (%)| ระดับผลกระทบของ AI ที่มีผลต่อตำแหน่งงาน (%)|Float|0 - 74.51
|Job Growth Rate|อัตราการเติบโตของการจ้างงาน|Float|-0.99 - 82.56|
|Education Level|ระดับการศึกษาที่ตำแหน่งงานต้องการ|Integer|1 - 5|

## 6.การวิเคราะห์ข้อมูลเชิงสำรวจ (Exploratory Data Analysis: EDA)
- ตรวจสอบการกระจายของข้อมูลแต่ละตัวแปร
- วิเคราะห์ความสัมพันธ์ระหว่างตัวแปรด้วย Correlation Heatmap
- การใช้กราฟ Pie Chart เพื่อแสดงความแตกต่างของข้อมูล
- วิเคราะห์ 10 อันดับตำแหน่งงานที่มีค่า AI Automation Risk (%) สูงที่สุดและต่ำที่สุด

![Top10High](Top10High.png)

![Top10Low](Top10Low.png)

## 7.ผลการวิเคราะห์ข้อมูล (Results)
จากการวิเคราะห์ข้อมูลผ่านกราฟต่างๆ สามารถสรุปความสัมพันธ์ของตัวแปรที่สำคัญได้ดังนี้:

### 1. ภาพรวมความสัมพันธ์ของตัวแปร (Correlation Matrix)

![Correlation_Matrix](Correlation_Matrix.png)

จากกราฟ Heatmap แสดงให้เห็นถึงความสัมพันธ์ระหว่างตัวแปรต่างๆ กับ `AI Automation Risk (%)` โดยพบว่า:
- ทุกตัวแปรมีความสัมพันธ์ต่อ AI Automation Risk (%) ในระดับที่ต่ำมาก

### 2. ความสัมพันธ์ระหว่าง Job Status ที่มีต่อ AI Automation Risk (%)

![Job_Status](Job_Status.png)

จากกราฟพบว่ากลุ่ม Decreasing มีค่าเฉลี่ยอยู่ที่ 49.68% น้อยกว่ากลุ่ม Increasing ที่มีค่าเฉลี่ยอยู่ที่ 50.08% โดยทั้ง 2 กลุ่มมีระดับความเสี่ยงใกล้เคียงกันอย่างมาก (แตกต่างกันเพียงแค่ประมาณ 0.40% เท่านั้น)

### 3. ความสัมพันธ์ระหว่าง Experience Required (Years) ที่มีต่อ AI Automation Risk (%)

![Experience_Required(1)](Experience_Required(1).png)

![Experience_Required(2)](Experience_Required(2).png)

จากกราฟพบว่าค่าเฉลี่ย AI Automation Risk (%) ในแต่ละ Education Level มีระดับที่ใกล้เคียงกันมากโดยอยู่ในช่วงรอบๆ 49-50% โดยสำหรับกลุ่มที่เริ่มต้นประสบการณ์น้อยสุดคือช่วง '0-2 Years' มีค่าความเสี่ยงเฉลี่ยอยู่ที่ 49.38% ซึ่งใกล้เคียงกับช่วงกลุ่มอื่นอย่างเห็นได้ชัด และไม่ได้แสดงแนวโน้มว่าจะมีความเสี่ยงสูงกว่าตำแหน่งงานที่ใช้ประสบการณ์ยาวนานกว่า

### 4. ความสัมพันธ์ระหว่าง Education Level ที่มีต่อ AI Automation Risk (%)

![Education_Level](Education_Level.png)

ข้อมูลทุกกลุ่มกระจายตัวและมีค่าเฉลี่ยที่เกาะกลุ่มกันอยู่อย่างหนาแน่นในช่วง ~49% - ~51% โดยเมื่อเปรียบเทียบค่าเฉลี่ยความเสี่ยงจากกลุ่มสูงที่สุดคือวุฒิอนุปริญญา (Level 2: Associate Degree ที่ 51.29%) กับกลุ่มต่ำที่สุดคือปริญญาโท (Level 4: Master's Degree ที่ 49.14%) จะพบว่าช่องว่างความเสี่ยงห่างกันเพียง 2.15% ซึ่งจากข้อมูลสามารถอธิบายได้ในเชิงว่าวุฒิการศึกษาจะสูงขึ้นหรือต่ำลงก็มีอัตราความเสี่ยงที่จะโดน AI เข้ามาแทนที่ในระดับที่แทบจะเท่ากันทั้งหมด

## 8.บทสรุป (Conclusion)
จากการวิเคราะห์ข้อมูลใน Dataset นี้พบว่าลักษณะงานต่างๆดังนี้ เช่น Job Status, AI Exposure (%), Remote Work Ratio (%), Experience Required (Years), Education Level เป็นปัจจัยที่มีความสัมพันธ์ต่อค่า AI Automation Risk (%) ในระดับต่ำและไม่สามารถที่จะใช้ลักษณะงานต่างๆเหล่านี้นำมาใช้เป็นเกณฑ์ในการเลือกนำ AI มาใช้แทนที่แรงงานในบางตำแหน่งได้ และจากข้อมูลสามารถอธิบายได้ว่าลักษณะของตำแหน่งงานที่แตกต่างกันก็มีอัตราเสี่ยงที่จะโดน AI เข้ามาแทนที่ในระดับที่แทบจะเท่ากัน นอกจากนี้ตัวแปรส่วนใหญ่เป็นข้อมูลที่มีลักษณะการกระจายแบบสม่ำเสมอโดยไม่มีค่าช่วงใดช่วงหนึ่งกระจุกตัวมากเป็นพิเศษ

## 9.ข้อเสนอแนะ (Recommendations)
- จากข้อมูลใน Dataset นี้ในการตัดสินใจเลือกนำ AI มาใช้แทนที่แรงงานบางตำแหน่งควรพิจารณาจากค่า AI Automation Risk (%) ที่มีระดับสูงและทำการวิเคราะห์ข้อมูลรายตำแหน่งแทน
