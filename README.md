# 📄 CV Tailor - Smart Resume Customization Tool
**CV Tailor** is a Streamlit-based web application that helps job seekers optimize their resumes for specific job descriptions. It analyzes your CV, compares it against job requirements, and generates a tailored resume with all necessary skills while preserving your original formatting.

---

## 🎯 Key Features

- **📤 Multi-Format Support**: Upload PDF or DOCX resumes
- **🔍 Intelligent Job Analysis**: Extracts required and preferred skills from job descriptions
- **📊 Match Scoring**: Get a percentage match score between your CV and the job
- **✨ Smart Skills Merging**: Combines your existing skills with missing job requirements
- **💾 Format Preservation**: Maintains your original CV layout, fonts, and design
- **📧 Cover Letter Generator**: Creates personalized motivation letters
- **📈 Visual Analytics**: Interactive dashboards with match gauges and skill badges

---

## 🚀 How It Works

### Architecture Overview

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Your CV   │────▶│  CV Parser   │────▶│  Skills DB  │
└─────────────┘     └──────────────┘     └─────────────┘
                                                   │
                                                   ▼
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│ Job Posting │────▶│  Job Analyzer│────▶│  Matcher    │
└─────────────┘     └──────────────┘     └─────────────┘
                                                   │
                                                   ▼
                                          ┌─────────────┐
                                          │ Match Score │
                                          │ + Results   │
                                          └─────────────┘
                                                   │
                                                   ▼
                                          ┌─────────────┐
                                          │ CV Exporter │
                                          │ (Tailored)  │
                                          └─────────────┘
```

### Technology Stack

**This is NOT an AI/ML project!** It uses rule-based algorithms:

- **Keyword Extraction**: Pre-defined dictionary of 100+ technical skills
- **Text Parsing**: Regular expressions (regex) for pattern matching
- **String Matching**: Case-insensitive exact matches
- **Document Processing**: PyPDF2 and python-docx libraries

**No LLM, No Machine Learning, No Neural Networks!**

---

## 📐 Match Score Calculation

The match score algorithm works as follows:

### Formula

```python
# 1. Required Skills Score (70% weight)
required_score = (matched_required_skills / total_required_skills) × 100

# 2. Preferred Skills Score (30% weight)
preferred_score = (matched_preferred_skills / total_preferred_skills) × 100

# 3. Overall Score
overall_score = (required_score × 0.7) + (preferred_score × 0.3)
```

### Example Calculation

**Job Requirements:**
- Required Skills: Python, SQL, Docker, Kubernetes, AWS (5 skills)
- Preferred Skills: React, TypeScript, Redis (3 skills)

**Your CV Has:**
- Matched Required: Python, SQL, Docker (3 out of 5 = 60%)
- Matched Preferred: React, TypeScript (2 out of 3 = 67%)

**Result:**
```
Overall Score = (60 × 0.7) + (67 × 0.3)
              = 42 + 20.1
              = 62.1%
```

### Score Interpretation

| Score Range | Meaning | Action |
|------------|---------|--------|
| 80-100% | 🎉 Excellent Match | Apply with confidence |
| 60-79% | 👍 Good Match | Add missing skills |
| 40-59% | ⚠️ Fair Match | Consider skill development |
| 0-39% | ❌ Poor Match | May not be suitable |

---

## 🔧 Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/cv-tailor.git
cd cv-tailor
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

**requirements.txt:**
```txt
streamlit==1.28.0
PyPDF2==3.0.1
python-docx==1.1.0
plotly==5.17.0
```

### Step 3: Run the Application

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

---

## 📖 User Guide

### Step 1: Upload Your CV

1. Click **"Choose your CV file"**
2. Upload a PDF or DOCX file
3. Wait for parsing (2-5 seconds)
4. Review extracted skills in the summary

### Step 2: Paste Job Description

1. Copy the complete job posting
2. Paste into the text area
3. Include job title, company, requirements, responsibilities
4. Click **"Analyze Job & Compare"**

### Step 3: Review Match Results

- Check your **overall match score**
- View **matched skills** (green badges)
- Review **missing skills** (red badges)
- See breakdown by required vs. preferred

### Step 4: Download Tailored CV

1. Click **"Generate Tailored CV"**
2. Your original CV format is preserved
3. Only the **Skills section** is updated
4. Soft skills are preserved
5. Hard skills are merged (existing + new)
6. Download DOCX file
7. Optionally generate a cover letter

---

## 🏗️ Project Structure

```
cv-tailor/
│
├── app.py                      # Main Streamlit application
├── cv_parser.py                # CV parsing and job analysis
├── cv_exporter.py              # DOCX export and formatting
├── requirements.txt            # Python dependencies
├── README.md                   # This file
│
└── uploaded_cv.docx            # Temporary upload (auto-created)
```

### File Descriptions

#### `app.py` (Main Application)
- **Purpose**: User interface and workflow orchestration
- **Components**:
  - Session state management
  - Tab-based navigation (Upload, Results, Download)
  - Visualization with Plotly
  - File upload/download handlers

#### `cv_parser.py` (Core Logic)
- **Classes**:
  - `KeywordExtractor`: Dictionary of 100+ technical skills
  - `CVParser`: Extracts text from PDF/DOCX, parses personal info
  - `JobDescriptionAnalyzer`: Identifies required/preferred skills
  - `KeywordMatcher`: Calculates match scores

#### `cv_exporter.py` (Export Engine)
- **Classes**:
  - `CVExporter`: Preserves original CV, updates only Skills section
  - `MotivationLetterGenerator`: Creates personalized cover letters

---

## 🔍 How Skills Are Extracted

### From Your CV

```python
# 1. Extract text from PDF/DOCX
raw_text = extract_text(file_path)

# 2. Search for keywords from dictionary
for skill in technical_skills:
    if re.search(r'\b' + skill + r'\b', text_lower):
        found_skills.add(skill)

# 3. Store in CV data structure
cv_data.skills = {'technical': sorted(list(found_skills))}
```

### From Job Description

```python
# 1. Find "Required" section
required_text = extract_section(text, "required|must have")

# 2. Categorize skills
for skill in all_skills:
    if skill in required_text:
        required_skills.append(skill)
    else:
        preferred_skills.append(skill)
```

### Skill Dictionary Sample

The system recognizes 100+ skills including:

**Programming Languages:**
- Python, Java, JavaScript, TypeScript, C++, C#, Go, Ruby, PHP, Swift, Kotlin

**Frameworks:**
- React, Angular, Vue, Django, Flask, Spring Boot, Node.js, Express

**Databases:**
- SQL, MySQL, PostgreSQL, MongoDB, Redis, Oracle, Cassandra

**Cloud & DevOps:**
- AWS, Azure, GCP, Docker, Kubernetes, Terraform, Jenkins, CI/CD

**Data Science:**
- Machine Learning, TensorFlow, PyTorch, Pandas, NumPy, Scikit-learn

---

## 🎨 How CV Formatting is Preserved

### The Challenge

Most CV tools recreate your resume from scratch, losing:
- ❌ Fonts and colors
- ❌ Layout and spacing
- ❌ Headers and footers
- ❌ Visual design elements

### Our Solution

```python
# 1. Load ORIGINAL document
doc = Document(original_file_path)

# 2. Find Skills section (exact header matching)
for i, para in enumerate(doc.paragraphs):
    if para.text.strip().upper() == 'SKILLS':
        skills_start = i

# 3. Remove only Skills content (not header)
for i in range(skills_start + 1, skills_end):
    para = doc.paragraphs[i]._element
    para.getparent().remove(para)

# 4. Extract existing soft skills
existing_soft_skills = extract_soft_skills(...)

# 5. Insert new content
# Format: "Soft Skills: Leadership • Teamwork • Communication"
# Format: "Hard Skills: Python • SQL • Docker • AWS"

# 6. Save document (all other sections untouched)
doc.save(output_path)
```

### Result

- ✅ Everything preserved except Skills section
- ✅ Soft skills maintained
- ✅ Hard skills merged (existing + new)
- ✅ Original fonts, colors, spacing intact

---

## 🔒 Privacy & Security

- **No data stored**: All processing happens locally in your browser session
- **No cloud uploads**: Files are processed in-memory
- **Temporary files**: Auto-deleted after processing
- **No tracking**: No analytics or user data collection

---

## 🐛 Troubleshooting

### Common Issues

**1. "Skills section not found"**
- **Cause**: Your CV doesn't have a section titled "SKILLS"
- **Fix**: The tool will add skills at the end

**2. "Error reading PDF"**
- **Cause**: PDF is encrypted or image-based
- **Fix**: Use DOCX format or OCR the PDF first

**3. "No skills detected"**
- **Cause**: Skills not in pre-defined dictionary
- **Fix**: Manually add skills to `KeywordExtractor.technical_skills`

**4. "Match score is 0%"**
- **Cause**: Job description skills don't match dictionary
- **Fix**: Ensure job posting uses standard technical terms

---

## 📊 Limitations

### What This Tool Does NOT Do

- ❌ **No AI**: Does not use ChatGPT, Claude, or any LLM
- ❌ **No Semantic Understanding**: Matches exact keywords only
- ❌ **No Context Analysis**: Doesn't understand job responsibilities
- ❌ **No Experience Matching**: Only compares skills
- ❌ **No PDF Export**: Only DOCX output (convert using Word)

### Accuracy Considerations

- **Keyword-based**: May miss synonyms (e.g., "JS" vs "JavaScript")
- **Case-sensitive handling**: Converts to lowercase for matching
- **Limited dictionary**: 100+ skills (expandable)
- **No fuzzy matching**: Must match exactly

---

## 🔮 Future Enhancements

- [ ] Add more skills to dictionary (soft skills, domain-specific)
- [ ] Support for multiple languages
- [ ] Export to PDF format
- [ ] Integration with LinkedIn API
- [ ] Synonym and fuzzy matching
- [ ] Experience and education matching
- [ ] ATS simulation for different systems (Greenhouse, Lever, etc.)

---

## 🤝 Contributing

Contributions are welcome! To add skills to the dictionary:

1. Edit `cv_parser.py`
2. Add skills to `KeywordExtractor.technical_skills`
3. Submit a pull request

---

## 📝 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Created by [Your Name]

**Contact:**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

---

## 🙏 Acknowledgments

- [Streamlit](https://streamlit.io) for the amazing web framework
- [python-docx](https://python-docx.readthedocs.io) for document processing
- [Plotly](https://plotly.com) for interactive visualizations

---

## ⚠️ Disclaimer

This tool is for **educational and personal use only**. Always review generated content before submitting applications. Match scores are approximations and may not reflect actual ATS systems used by employers.

**Remember:** A high match score doesn't guarantee an interview, and a low score doesn't mean you're unqualified. Use this tool as a guide, not a definitive assessment.

