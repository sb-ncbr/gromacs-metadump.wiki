# Overview

GROMACS MetaDump is designed to help you create FAIR metadata annotations to a biomolecular simulation dataset by extracting information from GROMACS files. The tool is freely available and requires no registration to use.

The tool provides three distinct modes of access: a web-based user interface for interactive use, a REST API for automated workflows, and a Python script running in the Docker container.

# Web application

## The Main Page

The main page allows uploading the chosen structure from computer files. The molecular structures can be uploaded in .TPR, .GRO and .TOP files type. The tool can process any combination of these three input files. Structures can be also provided in a .ZIP or .TAR(.GZ) archive. 

Users can add extra information by using the *ADD OPTIONAL METADATA* button. Fields that require manual input, such as dataset title, authors, funding information, and keywords, can be edited through this integrated metadata editor. Providing this metadata is beneficial for preparing your dataset for FAIR publishing.

![image1](https://github.com/user-attachments/assets/435635af-cbd3-42e0-bd69-c87e7a1010e0)

The *ANNOTATE* button redirects the user to the molecular structure annotation results page.

In the section **Session**, it is possible to access the result of annotation from previous submissions. Each session has a random ID assigned to ensure private access.

The Main page also offers **Examples**, which provide interesting information for the research community.

## Annotation results page

### Summary information about the structure

This information consists of the Session with ID of the structure, Job status and Session Expiration, which indicates when the data store will expire.

This section is followed by a list of all the file types used to create annotations.  
![image2](https://github.com/user-attachments/assets/9b545bf8-51d2-4486-8889-22c8bca3cd49)


### Result download

Users can preview and modify their metadata before finalizing the annotation using the *VIEW ANNOTATION*. They will be redirected to the website’s metadata editor, where they can edit optional annotations and review the automatically extracted ones.  
![image3](https://github.com/user-attachments/assets/8661afe0-8657-4c7a-9982-e4ff4728d0b3)

The web tool offers two export options, allowing users to download the metadata annotation as a JSON or YAML file.

.JSON \- 

.YAML file contains annotations for the dynamics experiment of molecular structure. This section contains structure identification data and experimental method information.
```
administrative:  
  name: MD Tutorial - Lysozyme in Water  
  description: http://www.mdtutorials.com/gmx/lysozyme/  
  creator: "0000-0002-7748-5590"
  publication_year: 2025  
  publishing_institution: "CEITEC, Masaryk University"
simulation:  
  forcefield: amber99
  inputrec:
      DispCorr: EnerPres
      QMMM: "false"
      bd-fric: 0
      comm-mode: Linear
      coulomb-modifier: Potential-shift
      nstcomm: 100
      nstenergy: 5000
      nsteps: 500000
      tcoupl: V-rescale
...
```
# HTTP API

In addition to the Web application, HTTP API is available for integration into workflows or other systems, such as data repositories. The user of the API will similarly to the web interface upload the .TPR, .GRO and .TOP, along with a JSON or YAML document for optional annotations, via a POST request. In response, the API returns a JSON document with the request ID attribute, which is then used to retrieve the results of the annotation pipeline. A subsequent GET request with the request ID parameter in the URL is then required to obtain metadata annotations.

# Command Line

The final option for executing GROMACS MetaDump is via the command line. This option eliminates the necessity for transmitting MD data over the internet, thereby ensuring on-premise functionality. However, the utilisation of a Docker is compulsory for the execution of the software, since we are employing a modified version of the GROMACS dump tool. The user is required to mount the data into the running container, execute the script, and retrieve the metadata annotations.

## Installation

1. Clone and build our version of GROMACS from the repository https://github.com/rrandiak/gromacs/tree/devel on `devel` branch.
    * Refer to the official installation guide: https://manual.gromacs.org/documentation/current/install-guide/index.html
2. Clone this repositoy - especialy `cli` folder of this repository.
3. Install requirements.txt if required.

or if you don't want to install anything, we have prepared our build of GROMACS with GROMACS MetaDump CLI in the Docker container:
```
cerit.io/ceitec-biodata/gromacs-metadump:v1.0
```

## Usage

### Basic usage

With TPR only, result in JSON format
```
pytohn3 gmxextract.py --tpr <path to TPR file> --format json
```

### Basic usage with container
```
docker run --rm -v <path_to_my_data>:/data cerit.io/ceitec-biodata/gromacs-metadump:v1.0 python3 gmxextract.py --tpr <path to TPR file> --format json
```


### Advanced usage
See the advanced documentation in the [README](https://github.com/sb-ncbr/gromacs-metadump/tree/main/cli).

# HTTP API

In addition to the Web application, HTTP API is available for integration into workflows or other systems, such as data repositories. The user of the API will similarly to the web interface upload the .TPR, .GRO and .TOP, along with a JSON or YAML document for optional annotations, via a POST request. In response, the API returns a JSON document with the request ID attribute, which is then used to retrieve the results of the annotation pipeline. A subsequent GET request with the request ID parameter in the URL is then required to obtain metadata annotations.

## 2. API Usage

The Web API is exposed publicly without authentication and it offers the same extraction functionality as `CLI` through the web asynchronously. Please refer to following supported API endpoints:

### 2.2 Endpoints

#### 2.2.1 Create Job

```
POST https://gmd.ceitec.cz/api/annotate
```

- **Form Data**:
  - Files (`tpr`, `gro`, `top`, `opt`, or archives)
  - Optional `keep=true|false`
- **Response** (HTTP 202 Accepted):

  ```json
  {
    "uuid":       "<job_uuid>",
    "status_url": "https://.../api/annotate/<job_uuid>",
    "results_url":"https://.../api/annotate/<job_uuid>/results"
  }
  ```

#### 2.2.2 Update Job

```
POST https://gmd.ceitec.cz/api/annotate/{uuid}
```

- **Form Data**: Additional files
- **Behavior**: Skips duplicates, re-queues the job
- **Response**:

  ```json
  { "uuid": "<job_uuid>" }
  ```

#### 2.2.3 Get Status

```
GET https://gmd.ceitec.cz/api/annotate/{uuid}
```

- **Response** (HTTP 200):

  ```json
  {
    "uuid":        "<job_uuid>",
    "status":      "pending" | "processing" | "completed",
    "created":     "2025-05-11T14:23:00Z",
    "options":     { "keep": false },
    "results_url": "https://.../api/annotate/<job_uuid>/results"  // if completed
  }
  ```

#### 2.2.4 Get Results

```
GET https://gmd.ceitec.cz/api/annotate/{uuid}/results
```

- **Response**:  JSON metadata file
- **Example**:

  ```bash
  curl -X GET https://gmd.ceitec.cz/api/annotate/$UUID/results -o metadata.json
  ```

#### 2.2.5 Delete Job (optional)

```
DELETE https://gmd.ceitec.cz/api/annotate/{uuid}
```

- **Form Data**: `pin=<6-digit PIN>`
- **Response** (HTTP 200):

  ```json
  { "message": "Job <uuid> deleted" }
  ```

---

## 3. Examples

### 3.1 `curl` Workflow

```bash
# 1) Create
resp=$(curl -s -X POST https://gmd.ceitec.cz/api/annotate   -F "tpr=@run.tpr"   -F "keep=true")
uuid=$(echo "$resp" | jq -r .uuid)

# 2) Poll until completed
while true; do
  status=$(curl -s https://gmd.ceitec.cz/api/annotate/"$uuid" | jq -r .status)
  echo "Status: $status"
  [[ $status == "completed" ]] && break
  sleep 5
done

# 3) Download results
curl -s https://gmd.ceitec.cz/api/annotate/"$uuid"/results -o metadata.json

# 4) Delete job (if desired)
# curl -s -X DELETE https://gmd.ceitec.cz/api/annotate/"$uuid" -F "pin=<PIN>"
```

# Optional metadata
```
{
    "administrative": {
        "creator": "0000-0002-7748-5590",
        "publication_year": 2025,
        "publishing_institution": "https://ror.org/009nz6031",
        "title": "GROMACS Tutorial - Lysozyme in Water",
        "identifier": "Persistant identifier - e.g. DOI"
    },
    "simulated_object": {
        "protein_id": [
            {
                "identifier": "1AKI",
                "type": "PDB ID | Uniprot ID"
            }
        ],
        "solvent": {
            "type": "Water | Water and Ions | Water and Organic Solvent | Other",
            "name": "",
            "concetration": ""
        },
        "ligand_id": [
            {
                "identifier": "...",
                "type": "PDB Ligand ID | PubChem CID | ChEMBL ID | DrugBank ID | ZINC ID | HMDB ID | KEGG Compound ID"
            }
        ]
    }
}
```



# Limitation

The current version of the JSON schema for describing datasets is focused on datasets  
created by GROMACS. That is, the schema uses attribute names based on the Gromacs parameters. Our metadata annotation extraction implementation is limited to GROMACS-generated datasets. The latest version of GROMACS MetaDump built on GROMACS 2024.3 is working for datasets created after 2015\.

# Bug reporting

If you encounter an error or have an idea for an improvement, please send a report to XXXX or open a GitHub issue. Thank you\!

