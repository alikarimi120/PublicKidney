
# 📊 Access to the UT Kidney Dataset

The UT Kidney dataset was previously described as comprising 570 ultrasound images from 281 patients. The local copy contains 594 image records. Each record includes the following files:

- DICOM file: Original DICOM file for each ultrasound image.
- Original PNG file: PNG format of the original ultrasound image.
- Label PNG file: PNG format of the labeled ultrasound image.
- Segmented points TXT file: Text file containing segmented points for each image.


## 📋 Dataset Specification

- **Task:** Kidney ultrasound image segmentation
- **Formats:** DICOM and PNG images, PNG masks, and TXT segmentation points

## 🔬 Dataset Features

- **Paired formats:** Each numbered image record includes DICOM and PNG images.
- **Segmentation annotations:** Each record is paired with a PNG mask and a file of segmented points.
- **Record index:** A CSV indexes the image and mask paths alongside patient codes.

<p align="center">
  <img src="images/sample.png" alt="Kidney ultrasound dataset examples" width="600"><br>
  <em>Example images from the UT Kidney dataset.</em>
</p>

## 📊 Dataset Statistics


- Previously reported: 570 images from 281 patients
- Local copy: 594 image records, each with a DICOM image, PNG image, PNG mask, and TXT file
- The records CSV contains 396 distinct nonempty patient codes; their relationship to the previously reported patient count needs clarification.

## 🗂️ Dataset Structure

```bash
public_kidney/
├── public_kidney_records.csv
├── images/
│   ├── 1/1.dcm
│   ├── 1/1.png
│   └── ...
└── masks/
    ├── 1/1.png
    ├── 1/1.txt
    └── ...
```

## 💻 Code & Resources

Sample codes, experimental results, and pre-trained models are described as available in this repository:

**🔗 [PublicKidney repository](https://github.com/alikarimi120/PublicKidney)**

## 📥 How to Access

To request access to the UT Kidney dataset, please complete the following form:

**🔗 [Access Request Form via Google Forms](https://forms.gle/8zH4yLn2GjM3ETpx5)**

## 🏥 Ethical Considerations

The study was approved by the Physical Education and Sport Sciences at the University of Tehran (approval code: **IR.UT.SPORT.REC.1402.127**). Participants provided written informed consent; images were assigned coded identifiers and shared with patient consent.

## 📜 Usage Policy

By accessing the dataset, you agree to:

✅ Use the dataset **solely for academic and non-commercial research purposes**

✅ Properly **cite the related publication** in any resulting research outputs

✅ **Not redistribute** the dataset to third parties without explicit permission

✅ Comply with all **ethical standards and regulations** regarding medical data usage

✅ Protect patient privacy and **not attempt to re-identify individuals**

## 📧 Official Contact

**Ali Karimi**

School of Electrical and Computer Engineering, College of Engineering, University of Tehran, Tehran, Iran

- 📧 **Email:** [aliiikarimi@ut.ac.ir](mailto:aliiikarimi@ut.ac.ir), [alikarimi120@gmail.com](mailto:alikarimi120@gmail.com)
- 🐙 **GitHub:** [@alikarimi120](https://github.com/alikarimi120)
- 💼 **LinkedIn:** [alikarimi120](https://www.linkedin.com/in/alikarimi120/)

## 📚 Citation

If you use this dataset in your research, please cite the following paper:

```bibtex
@article{UT,
  title={Title},
  author={Name},
  journal={arXiv},
  year={2021}
}
```
## 📄 License

Academic use is permitted. For commercial use, please contact us for permission.
