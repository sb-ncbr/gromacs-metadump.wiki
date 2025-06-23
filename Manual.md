# Overview

GROMACS MetaDump is designed to help you create FAIR metadata annotations to a biomolecular simulation dataset by extracting information from GROMACS files. The tool is freely available and requires no registration to use.

The tool provides three distinct modes of access: a web-based user interface for interactive use, an API for automated workflows, and a Python script running in the Docker container.

You can install your own instance of the software by following the [installation instructions](./manual#Running-own-instance). If you don't want to install anything, a ready-to-use web interface is available at https://gmd.ceitec.cz.

# Web application

## 1. The Main Page

![manual-frontpage](https://github.com/user-attachments/assets/10f43d0e-051b-449a-9aa3-355aae12ba60)

### Uploading data (A)
The main page allows uploading the chosen structure from computer files. The molecular structures can be uploaded in .tpr, .gro and .top file types. The tool can process any combination of these three input files. Structures can also be provided in a .zip or .tar(.gz) archive. 

### Submit & Annotate (B)
The *ANNOTATE* button redirects the user to the molecular structure annotation results page.

### Add optional metadata (C)
Users can add extra information by using the *ADD OPTIONAL METADATA* button. Fields that require manual input, such as the dataset title and authors, can be edited through this integrated metadata editor. Providing this metadata is beneficial for preparing your dataset for FAIR publishing.

![image1](https://github.com/user-attachments/assets/435635af-cbd3-42e0-bd69-c87e7a1010e0)

### Examples
The Main page showcases GROMACS MetaDump's output on three selected **Examples**, which provide interesting information for the research community.

### Sessions
In the section **Session**, it is possible to access the result of annotation from previous submissions. Each session has a random ID assigned to ensure private access. This section will show up only if you have previous annotation jobs.


## 2. Annotation results page

### Summary information about the structure

This information consists of the Session with ID of the structure, Job status and Session Expiration, which indicates when the data store will expire.

This section is followed by a list of all the file types used to create annotations. 

Users are able to download metadata annotations in JSON or YAML format by clicking on the button *DOWNLOAD METADATA*

Users can preview and modify their metadata before finalising the annotation using the *VIEW ANNOTATION*. They will be redirected to the website’s metadata editor, where they can edit optional annotations and review the automatically extracted ones.  

![manual-annotations-results](https://github.com/user-attachments/assets/e8f53186-46f7-4b29-b41c-ebacb6985cfc)

## 3. Annotation editor

The user is directed to the annotation page by clicking the *VIEW ANNOTATION* button on the annotation result page. On this page, the user can edit optional annotations and review those that have been automatically extracted.

The layout of the page is divided into main and side panels. The central panel features a horizontal menu that allows the user to choose from four groups of metadata that can be manually edited.

* In the **ADMINISTRATIVE** section, users can edit basic information such as the dataset name, author, and year of publication. They can also add details about the software used for simulation, including its name and version.

* In the **OBJECT** section, users can modify information regarding the protein, ligand, and solvent involved in the experiment.

* The **SIMULATION** section provides options for editing detailed information about the simulation experiment.

* In the last section, **SYSTEM**, users can update data about the simulation model and the dimensions of the simulation box.

On the right side of the page, users can select which data section they want to download. The web tool offers two export options, allowing users to download the metadata annotation as a JSON or YAML file.

![image](https://github.com/user-attachments/assets/fb7184bc-547e-42e2-b301-bb50569f11d5)

### Example of `yaml` output
The `.yaml` file contains annotations for the dynamics experiment of molecular structure. This section contains structure identification data and experimental method information.
```YAML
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
# API Usage
In addition to the web application, an HTTP API is available to integrate into workflows or other systems, such as data repositories. Users of the API will upload the .tpr, .gro, and .top, along with a JSON or YAML document for optional annotations, similarly to the web interface, via a POST request. In response, the API returns a JSON document containing a request ID attribute, which can be used to retrieve the results of the annotation pipeline. A subsequent GET request with the request ID parameter in the URL is then required to obtain metadata annotations.

### Endpoints

#### Create Job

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
    "results_url":"https://.../api/annotate/<job_uuid>/results",
    "pin": "number_code_pin"
  }
  ```

#### Update Job

```
POST https://gmd.ceitec.cz/api/annotate/{uuid}
```

- **Form Data**: Additional files
- **Behavior**: Skips duplicates, re-queues the job
- **Response**:

  ```json
  { "uuid": "<job_uuid>" }
  ```

#### Get Status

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

#### Get Results

```
GET https://gmd.ceitec.cz/api/annotate/{uuid}/results
```

- **Response**:  JSON metadata file
- **Example**:

  ```bash
  curl -X GET https://gmd.ceitec.cz/api/annotate/$UUID/results -o metadata.json
  ```

#### Delete Job (optional)

```
DELETE https://gmd.ceitec.cz/api/annotate/{uuid}
```

- **Form Data**: `pin=<6-digit PIN>`
- **Response** (HTTP 200):

  ```json
  { "message": "Job <uuid> deleted" }
  ```

---

### Example of API usage (with `curl`)

```bash
# 1) Create a job
# A file in tpr format is required (in this example the file is named run.tpr)
resp=$(curl -s -X POST https://gmd.ceitec.cz/api/annotate -F "tpr=@run.tpr" -F "keep=true")
uuid=$(echo "$resp" | jq -r .uuid)

# 2) Wait until the job is completed
while true; do
  status=$(curl -s https://gmd.ceitec.cz/api/annotate/"$uuid" | jq -r .status)
  echo "Status: $status"
  [[ $status == "completed" ]] && break
  sleep 5
done

# 3) Download the results
# A file with metadata annotations (metadata.json) is created
curl -s https://gmd.ceitec.cz/api/annotate/"$uuid"/results -o metadata.json

# 4) Delete job results from the server (if desired)
# curl -s -X DELETE https://gmd.ceitec.cz/api/annotate/"$uuid" -F "pin=<PIN>"
```

# Command Line Usage

Another way to execute GROMACS MetaDump is through the command line. This option eliminates the necessity for transmitting molecular dynamics (MD) data over the internet, thereby ensuring on-premise functionality. However, the utilisation of Docker is compulsory for the execution of the software, since a modified version of the GROMACS dump tool is employed. The user is required to mount the data into the running container, execute the script, and then retrieve the metadata annotations. 

## Installation

Installation requires downloading and installing our GROMACS `gmx dump` utility version, which has been modified to export data about the simulation in JSON format effectively.

1. git clone -b freeze/v2025.1 https://github.com/sb-ncbr/gromacs.git /path/to/download/gromacs
2. Build and install this GROMACS
  - Refer to the official installation guide: https://manual.gromacs.org/documentation/current/install-guide/index.html
3. Clone this repository - especially the cli folder of this repository.
4. Install `requirements.txt` in `cli` folder.

Ensure `gmx` binary is at `/opt/gromacs/bin/gmx` or for any custom path you will have to specify `--gmx_bin` for the extractor script.

Or if you don't want to install anything, we have prepared our build of GROMACS with GROMACS MetaDump CLI in the Docker container:

```
cerit.io/ceitec-biodata-pub/gromacs-metadump-worker:latest
```

## Usage

### Basic usage

With TPR only, the result is in JSON format
```
python3 gmxextract.py --tpr <path to TPR file> --format json
```
By default, output is JSON to stdout.

### Basic usage with container
```
docker run --rm -v $(pwd)/data:/data cerit.io/ceitec-biodata-pub/gromacs-metadump-worker \
       python3 gmxextract.py --tpr /data/run.tpr --format json
```

### Supported Options

| Option             | Description                                                                 |
| ------------------ | --------------------------------------------------------------------------- |
| `--tpr PATH`       | **(Required)** Path to the `.tpr` file.                                      |
| `--gro PATH`       | Path to the `.gro` structure file.                                           |
| `--top PATH`       | Path to the `.top` topology file.                                            |
| `--opt PATH`       | Path to an optional metadata file (`.json` or `.yaml`).                      |
| `--archive PATH`   | Path to an archive (`.zip`, `.tar`, `.gz`, etc.), processes all contained files. |
| `--gmx_bin PATH`   | Location of your `gmx` binary (default: `/opt/gromacs/bin/gmx`).             |
| `--format FORMAT`  | Output format: `json` or `yaml` (default: `json`).                           |
| `--verbose`        | Print detailed command and parsing logs.                                     |

> **Note:** If `--archive` is provided, individual file flags are ignored.

### Examples

- **Extract from TPR only**  
  ```bash
  python3 gmxextract.py --tpr run.tpr --verbose
  ```

- **Extract from multiple inputs**  
  ```bash
  python3 gmxextract.py --tpr run.tpr --gro run.gro --top topol.top --opt extra.json --format yaml
  ```

- **Extract with custom GROMACS binary**
This is mainly used if you are using more versions of GROMACS - our custom and your general GROMACS.
  
  ```bash
  python3 gmxextract.py --tpr run.tpr --gro run.gro --top topol.top --opt extra.json --format yaml --gmx_bin /path/to/gmx
  ```

- **Extract from archive**  
  ```bash
  python3 gmxextract.py --archive simulation.zip
  ```
### More examples and advanced usage
See the advanced documentation in the [README](https://github.com/sb-ncbr/gromacs-metadump/tree/main/cli).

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

# Running own instance
If you want to run your own instance of GROMACS MetaDump, you can do by following the steps below. Docker must be installed on your machine (https://docs.docker.com/get-started/get-docker/).

```bash
# Clone the repository
git clone https://github.com/sb-ncbr/gromacs-metadump.git

# Change to the MetaDump directory
cd gromacs-metadump

# If you you would like to also build own MetaDump Docker images (otherwise prepared images will be downloaded from our registry)
docker compose build

# Start the Docker containers
docker compose up -d

# If you would like to try the prepared examples in the web interface, there is a need to run the example.sql file to fill the database with examples
docker compose exec -T postgres psql -U postgres -d gmxmetadump < examples.sql
```

For example, you can now use the MetaDump API at `http://localhost:5000/api/annotate` according to [API specification](#API-Usage). 

# Limitation

The current version of the JSON schema for describing datasets is focused on datasets created by GROMACS. That is, the schema uses attribute names based on the Gromacs parameters. Our metadata annotation extraction implementation is limited to GROMACS-generated datasets. The latest version of GROMACS MetaDump is working for GROMACS datasets created after 2015.

GROMACS MetaDump currently supports a subset of all GROMACS simulation file types. This limitation affects the annotation of water model and force field parameters. GROMACS MetaDump infers these annotations from the filenames of .itp files included in the analysed .top file, which may not always accurately reflect their actual contents, especially in cases involving custom or modified files.

# Bug reporting

If you encounter an error or have an idea for an improvement, please send a report to Adrián Rošinec ([adrian@muni.cz](mailto:adrian@muni.cz)) or open a [GitHub issue](https://github.com/sb-ncbr/gromacs-metadump/issues). Thank you\!
