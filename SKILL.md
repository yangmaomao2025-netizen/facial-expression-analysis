# Facial Expression Analysis Skill

Analyze facial action units (AUs) from OpenFace/OpenFace2.0 output data with comprehensive visualization capabilities including radar charts, heatmaps, and statistical analysis.

## Capabilities

### Data Analysis
- **Parse OpenFace Data**: Process OpenFace/OpenFace2.0 CSV output
- **Action Unit Analysis**: Analyze AU presence, intensity, and frequency
- **Statistical Analysis**: Compute correlations, significance tests
- **Confidence Analysis**: Evaluate detection confidence distributions

### Visualization
- **AU Radar Chart**: Visualize AU presence/absence patterns
- **Significant AU Comparison**: Compare AU frequencies between groups
- **AU Correlation Heatmap**: Show relationships between AUs
- **Gender-Specific Heatmaps**: Separate analysis by gender
- **Confidence Distribution**: Histogram of detection confidence
- **AU Bar Charts**: Compare AU intensity between groups

### Report Generation
- **Comprehensive Reports**: Generate detailed analysis reports
- **Statistical Summaries**: Mean, std, p-values
- **Export Options**: PNG, SVG, PDF formats

## Usage Examples

### Basic Analysis
```
"Analyze OpenFace data: ./data/facial_data.csv"
"Parse OpenFace output: participant_001.csv"
```

### Visualization
```
"Generate AU radar chart for participant 001"
"Create AU correlation heatmap"
"Show confidence distribution for all participants"
"Compare significant AUs between male and female"
```

### Statistical Analysis
```
"Compute AU correlations"
"Perform significance test on AU1 between groups"
"Calculate mean AU intensity per participant"
```

### Report Generation
```
"Generate comprehensive facial analysis report"
"Export comparison report as PDF"
"Summarize AU statistics for all participants"
```

## Supported Data Formats

| Format | Source | Extension |
|--------|--------|-----------|
| OpenFace 2.0 | OpenFace | .csv |
| OpenFace Classic | OpenFace | .csv |
| FACS 5.0 | FACET | .csv |
| BP4D+ | BP4D+ | .csv |

## Common Action Units (AU)

| AU | Name | Description |
|----|------|-------------|
| AU1 | Inner Brow Raiser | 眉毛内角抬起 |
| AU2 | Outer Brow Raiser | 眉毛外角抬起 |
| AU4 | Brow Lowerer | 眉毛降低 |
| AU5 | Upper Lid Raiser | 上眼睑抬起 |
| AU6 | Cheek Raiser | 脸颊抬起 |
| AU7 | Lid Tightener | 眼睑收紧 |
| AU9 | Nose Wrinkler | 皱鼻 |
| AU10 | Upper Lip Raiser | 上唇抬起 |
| AU12 | Lip Corner Puller | 嘴角拉伸 |
| AU14 | Dimpler | 酒窝 |
| AU15 | Lip Corner Depressor | 嘴角压低 |
| AU17 | Chin Raiser | 下巴抬起 |
| AU20 | Lip Stretcher | 嘴唇拉伸 |
| AU23 | Lip Tightener | 嘴唇收紧 |
| AU24 | Lip Pressor | 嘴唇压迫 |
| AU25 | Lips Part | 嘴唇分开 |
| AU26 | Jaw Drop | 下颌下垂 |
| AU28 | Lip Suck | 吸嘴唇 |

---

*Part of OpenClaw Analysis Suite*
