## Sample data variables

### Template Structure and Guidelines for Input

This guide is designed to help users understand and correctly input data into the [HIVseqDB sample metadata template](https://github.com/AlfredUg/HIVseqDB/blob/main/data/Santiago2016_short.csv). 

The template consists of the following fields:

**sampleName:** A unique identifier for each sample.
- Provide a unique identifier for each sample.
- Example: SRR4089867

**samplingDate:** Date of sample collection in the format YYYY-MM-DD.
- Use the format YYYY-MM-DD.
- Example: 2018-03-15

**viralLoad:** Viral load measurement for the sample.
- Numerical value representing the viral load.
- Example: 88768

**cd4:** CD4 count for the sample.
- Numerical value representing the CD4 count.
- Example: 167

**gender:** Gender of the individual (M/F).
- Use 'M' for male and 'F' for female.
- Example: F

**age:** Age of the individual.
- Numerical value representing the age.
- Example: 42

**location:** Location information.
- Provide the location information related to the sample.
- Be consistent with the format or use 'NA' for unknown locations.

**literacy:** Literacy level of the individual.
- Indicate the literacy level of the individual.
- Use categories like 'Primary', 'High School', 'Degree/Technician', or 'NA' for unknown.

**employment:** Employment status of the individual.
- Specify the employment status of the individual.
- Options can include 'Employed', 'Unemployed', 'Student', e.t.c, or 'Unknown'.

**riskFactors:** Risk factors associated with the individual.
- Describe any risk factors associated with the individual.
- Use categories like 'Heterosexual', 'MSM' (Men who have Sex with Men), 'Bisexual', 'unknown', e.t.c.

**maritalStatus:** Marital status of the individual.
- Specify the marital status of the individual.
- Options may include 'Single', 'Married', 'Domestic Partnership', or 'Unknown'.

**regimen:** Treatment regimen information.
- Provide information about the treatment regimen.
- Use 'NA' if not applicable.

**regimenStart:** Start date of the treatment regimen.
- Use the format YYYY-MM-DD.
- Example: 2018-03-15

**project:** Project identifier.
- Project ID is a string that identifies a set of data uploaded in a single lot.
- For example, the template contains information related to the project identifier, PRJNA340290. Every sample within the template is linked to this specific project ID.
- It is crucial to specify this information during the data upload process on the data upload page, ensuring that HIVseqDB can appropriately link the FASTQ files with the corresponding sample metadata.
- Additionally, it's important to note that HIVseqDB analyzes data based on projects. Therefore, it is necessary to specify the project ID associated with the data intended for analysis.




- It is important to note that data and analysis results are categorised by their associated project ID.


## Report templates and logos


## Changing the footer
