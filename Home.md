# WARNING: 
### NanoLIMS is currently under major re-construction. Suggestion by developers is to not pull current version at this time. A formal release will be created when changes have been finalized. Thank you for your understanding. Please email myself if you have any questions (cheinle@ntu.edu.sg) Apologies for any inconvenience. CHEINLE - Oct 15, 2016 



# Welcome to the NanoLIMS wiki!

# NanoLIMS, A Simple Open-Source Laboratory Information Management System for Small Metagenomic Labs

## What is a LIMS?    
A Laboratory Information Management Systems (LIMS) is a tool to manage many types of sample information which a lab would like to store. LIMS come in many types, ranging from simple sample meta-data storage (like NanoLIMS) to those which record and track NGS sequencing pipelines and perform and store sample analysis (even some electronic lab notebooks overlap into what may be called a LIMS). Because science is so diverse, there are further division of LIMS from function to specificity for research and medical. 

A comprehensive list of LIMS can be found at:   
https://omictools.com/lims-category   


## What is NanoLIMS and what makes it unique?    

NanoLIMS is capable of storing sample meta-data for sample collection and downstream processing. It is unique in that it is not specific to NGS sequencing pipelines or analysis, but rather is a LIMS to be used for small labs that collect data prior to sending it out to other labs for sequencing. Users can store and retrieve data for sample collection, DNA/RNA extraction, and custom fields specific to your own lab (this latter accomplish by an admin creating these fields). NanoLIMS can also record information for read submission to public databases as well as recording and creating a sample sheet for downstream processing in sequencing pipeline*.

*at this time, is specific to Clarity LIMS run manager 

## How do I get started?    

1) To start, please use the following documentation to decide which installation manual to use [Installation Decision Tree](https://github.com/cheinle/NanoLIMS/wiki/installation-decision-tree)  
<img src="https://docs.google.com/drawings/d/18nvQsv37nzHn4TGkGvZKSUTyw7hyXd4cNDNpgQ-VW2M/pub?w=480&amp;h=360">   

If you are wanting to quickly view a NanoLIMS demo, please consider [NanoLIMS v2.0 Hosted Installation (via AWS Lightsail)](https://github.com/cheinle/NanoLIMS/wiki/NanoLIMS--v2.0-Hosted-Installation-(via-AWS-Lightsail)) and choose to install NanoLIMS demo when prompted.    

2) Follow the [NanoLIMS v2.0 Manual For Admin](https://github.com/cheinle/NanoLIMS/wiki/NanoLIMS-v2.0-Manual-For-Admin) to start setting up the LIMS.  
<img src="https://docs.google.com/drawings/d/1WwasRf3Yfj3APM7EBW5_voRznVcte9m7gJxjC0cHMGU/pub?w=480&amp;h=360">

3) Follow the [NanoLIMS v2.0 Manual For Basic Usage](https://github.com/cheinle/NanoLIMS/wiki/NanoLIMS-v2.0-Manual-For-Basic-Usage) to begin recording samples  
<img src="https://docs.google.com/drawings/d/12nQWAHobKy-6Py4l5jCRXbl00fMX-FjLzsTXseRlcKU/pub?w=480&amp;h=360">

##Synopsis

Laboratory Information Management Systems (LIMS) have grown and changed over the years from simple reporting tools to more elaborate packages including instrument integration, analysis, and complex workflows. At its most basic, LIMS allows users to easily record and access various sample metadata. As the cost of sequencing continues to fall, smaller groups increasingly initiate and manage larger sequencing projects, and must take on the complexity of data storage for high volumes of samples. This has created a need for low cost LIMS that contain flexible input fields to accommodate the unique nature of individual labs. Many labs do not have a dedicated IT position, so LIMS must also be easy to setup and maintain with minimal technical proficiency. 

NanoLIMS is a free and open source web-based application that is available for deployment and customization via GitHub at no cost. NanoLIMS focus is to store sample collection and processing metadata prior to sequencing and analysis pipelines. NanoLIMS was built with the intended use by environmental metagenomics labs and in addition to storing generic sample collection information and DNA/RNA processing information, the user can also add fields specific to the users lab. NanoLIMS can produce a basic sequencing submission form compatible with the proprietary Clarity LIMS system used by some sequencing facilities. To help ease the technical burden associated with web-deployment, NanoLIMS suggests use of commercial web-hosting combined with easy to use NanoLIMS bash scripts for ease of set-up. NanoLIMS documentation gives examples using one product, Amazon Web Services Lightsail.

NanoLIMS overcomes key challenges common in LIMS by giving labs access to a low-cost and open source tool that also has the flexibility to meet individual lab needs by allowing custom recording fields. NanoLIMS manages simple installation through use of easy to run bash scripts combined with suggested web-hosting for simple deployment. By making the web application open source and hosting it on GitHub, we hope to encourage the community to build upon NanoLIMS, making it more robust and tailored to the needs of more researchers.

**Originally Developed and Deployed:**    
Development: XAMPP v3.2.1 - Apache 2.4.10, MySQL 5.6.20 (no STRICT_TRANS_TABLES mode), PHP 5.5.15 (with mysqli module), phpmyadmin 4.2.7.1  
Production: LAMPP - Apache 2.2.15 , MySQL 5.5.43 (no STRICT_TRANS_TABLES mode), PHP 5.5.25 (with mysqli module), phpmyadmin 4.4.9  


##Authors/Contact Info

Cassie Heinle

cheinle@ntu.edu.sg

Singapore Center For Environmental Life Sciences and Engineering

Nanyang Technological University

www.scelse.sg

Email bugs and feature requests to: cheinle@ntu.edu.sg


##License
[Read LICENSE] (https://github.com/cheinle/NanoLIMS/blob/master/license.md)

