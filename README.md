# BIAN Service Domain Hierarchy Extractor

## Overview

This Python-based tool extracts a comprehensive hierarchical breakdown of all **Business Areas**, **Business Domains**, and **Service Domains** from the BIAN Model API. For each Service Domain, it captures detailed information including:

- **Control Record** with its attributes
- **Behaviour Qualifiers (BQ)** with their service operations
- **Service Operations**
- **Service Domain Attributes:**
  - FunctionalPattern
  - GenericArtifact
  - BehaviorQualifierType
  - ExecutiveSummary
  - ExamplesOfUse
  - RoleDefinition
  - KeyFeatures

## Features

✓ **JWT Bearer Token Authentication** - Secure API access with automatic token management
✓ **Hierarchical Data Extraction** - Organized Business Area → Domain → Service Domain structure
✓ **Multiple Output Formats** - JSON and CSV export options
✓ **Comprehensive Logging** - Detailed logging to both console and file
✓ **Error Handling** - Robust error handling and recovery
✓ **Environment-based Configuration** - Secure credential management via .env file

## Prerequisites

- Python 3.7 or higher
- pip (Python package manager)
- Access to BIAN Model API endpoint
- Valid username and password for authentication

## Installation

### 1. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Environment Variables

Edit the `.env` file with your configuration:

```env
# API Configuration
API_BASE_URL=https://your-bian-api-endpoint.com
API_USERNAME=your_username
API_PASSWORD=your_password

# API Parameters
ORGANISATION=BIAN
VERSION=14.0.0

# Output Configuration
OUTPUT_FORMAT=json
OUTPUT_FILE_NAME=bian_service_domains_hierarchy.json

# Pagination
RECORDS_PER_PAGE=100

# Logging
LOG_LEVEL=INFO
LOG_FILE=bian_extraction.log
```

## Configuration Details

### API Configuration

| Variable | Description | Example |
|----------|-------------|---------|
| `API_BASE_URL` | Base URL of BIAN Model API | `https://api.bian.org/v3` |
| `API_USERNAME` | Your BIAN API username | `your_username` |
| `API_PASSWORD` | Your BIAN API password | `your_password` |

### API Parameters

| Variable | Description | Default |
|----------|-------------|---------|
| `ORGANISATION` | BIAN organisation identifier | `BIAN` |
| `VERSION` | BIAN model version | `14.0.0` |

### Output Configuration

| Variable | Description | Options |
|----------|-------------|---------|
| `OUTPUT_FORMAT` | Export format | `json`, `csv` |
| `OUTPUT_FILE_NAME` | Output file name | `bian_service_domains_hierarchy.json` |

### Logging Configuration

| Variable | Description | Options |
|----------|-------------|---------|
| `LOG_LEVEL` | Logging verbosity | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `LOG_FILE` | Log file name | `bian_extraction.log` |

## Usage

### Basic Execution

```bash
python bian_extractor.py
```

### With Custom Environment

For development or testing with different configurations, create multiple `.env` files:

```bash
# Create environment-specific config
cp .env .env.dev

# Run with specific config
export $(cat .env.dev | xargs) && python bian_extractor.py
```

## Output Structure

### JSON Output Format

```json
{
  "metadata": {
    "extraction_date": "2024-02-25T10:30:45.123456",
    "organisation": "BIAN",
    "version": "14.0.0",
    "total_business_areas": 5,
    "total_business_domains": 25,
    "total_service_domains": 150,
    "extraction_duration": "0:05:32.123456"
  },
  "business_areas": [
    {
      "bian_id": "ba-001",
      "uid": "BIAN-14.0.0-ba-001",
      "name": "Life Cycle Support",
      "display_name": "Life Cycle Support",
      "description": "...",
      "status": "Registered",
      "business_domains": [
        {
          "bian_id": "bd-001",
          "uid": "BIAN-14.0.0-bd-001",
          "name": "Customer Access",
          "display_name": "Customer Access",
          "description": "...",
          "status": "Registered",
          "service_domains": [
            {
              "bian_id": "sd-001",
              "uid": "BIAN-14.0.0-AccountRecovery",
              "name": "Account Recovery",
              "display_name": "Account Recovery",
              "description": "...",
              "functional_pattern": "...",
              "generic_artifact": "...",
              "behavior_qualifier_type": "...",
              "executive_summary": "...",
              "examples_of_use": [],
              "role_definition": "...",
              "key_features": [],
              "control_record": {
                "uid": "...",
                "name": "Control Record Name",
                "description": "...",
                "bian_id": "...",
                "attributes": [
                  {
                    "name": "attribute_name",
                    "description": "...",
                    "type": "...",
                    "data_type": "..."
                  }
                ]
              },
              "behaviour_qualifiers": [
                {
                  "uid": "...",
                  "name": "BQ Name",
                  "description": "...",
                  "bian_id": "...",
                  "attributes": [...],
                  "service_operations": [...]
                }
              ],
              "service_operations": [...]
            }
          ],
          "service_domain_count": 10
        }
      ],
      "domain_count": 5,
      "service_domain_count": 50
    }
  ]
}
```

### CSV Output Format

| Business_Area | Business_Domain | Service_Domain | Service_Domain_UID | Functional_Pattern | Generic_Artifact | Behavior_Qualifier_Type | Executive_Summary |
|---|---|---|---|---|---|---|---|
| Life Cycle Support | Customer Access | Account Recovery | BIAN-14.0.0-AccountRecovery | ... | ... | ... | ... |

## API Endpoints Used

### Authentication
- `POST /Token/authenticate` - Obtain JWT Bearer token

### Data Extraction
- `GET /BusinessAreas` - Fetch all business areas
- `GET /BusinessDomainsByBusinessAreaBianId/{bianId}` - Fetch business domains
- `GET /ServiceDomainsBasicByBusinessDomainBianId/{bianId}` - Fetch service domains
- `GET /v2/ServiceDomainByUID/{uid}` - Fetch service domain details
- `GET /v2/ControlRecordByUID/{uid}` - Fetch control record
- `GET /v2/BehaviourQualifiersByUID/{uid}` - Fetch behaviour qualifiers

## Troubleshooting

### Authentication Failed
- Verify `API_USERNAME` and `API_PASSWORD` in .env file
- Check if user account has API access permissions
- Verify `API_BASE_URL` is correct

### No Data Retrieved
- Confirm API endpoint is accessible
- Check network connectivity
- Verify API status
- Enable DEBUG logging to see detailed error messages:
  ```env
  LOG_LEVEL=DEBUG
  ```

### Performance Issues
- Reduce `RECORDS_PER_PAGE` value
- Check network bandwidth
- Monitor API rate limits
- Consider running during off-peak hours

### Output File Not Generated
- Verify write permissions in current directory
- Check disk space availability
- Verify `OUTPUT_FILE_NAME` path is valid
- Check log file for detailed errors

## Logging

### Log Levels

| Level | Description |
|-------|-------------|
| DEBUG | Detailed diagnostic information |
| INFO | General informational messages |
| WARNING | Warning messages for potentially problematic situations |
| ERROR | Error messages for serious problems |
| CRITICAL | Critical errors that may cause program termination |

### Log Output
- **Console:** Real-time logs displayed in terminal
- **File:** Persistent logs saved to configured log file

### Example Log Output
```
2024-02-25 10:30:45 - __main__ - INFO - BIAN Service Domain Hierarchy Extractor
2024-02-25 10:30:45 - __main__ - INFO - API Endpoint: https://api.bian.org/v3
2024-02-25 10:30:45 - __main__ - INFO - Authenticating with BIAN API...
2024-02-25 10:30:46 - __main__ - INFO - ✓ Authentication successful
2024-02-25 10:30:46 - __main__ - INFO - ================================================================================
2024-02-25 10:30:46 - __main__ - INFO - Starting BIAN Service Domain Hierarchy Extraction
2024-02-25 10:30:46 - __main__ - INFO - ================================================================================
2024-02-25 10:30:47 - __main__ - INFO - Fetching Business Areas...
2024-02-25 10:30:48 - __main__ - INFO - ✓ Retrieved 5 Business Area(s)
```

## Security Considerations

⚠️ **Important Security Points:**

1. **Never commit `.env` file to version control**
   ```bash
   echo ".env" >> .gitignore
   ```

2. **Use environment-specific credentials**
   - Keep separate credentials for dev/test/prod environments

3. **Protect log files**
   - Log files may contain sensitive information
   - Restrict access to log files appropriately

4. **API Access Control**
   - Use service accounts with minimal required permissions
   - Rotate credentials regularly

5. **HTTPS Only**
   - Ensure API_BASE_URL uses HTTPS
   - Certificate validation is enabled by default

## Performance Tips

1. **Batch Processing:** Run during off-peak hours
2. **Adjust Pagination:** Tune `RECORDS_PER_PAGE` based on API limits
3. **Parallel Processing:** For multiple organisations/versions, create separate configs
4. **Caching:** Store results locally and update periodically
5. **Network Optimization:** Use local API mirrors if available

## Support and Documentation

For more information about BIAN:
- [BIAN Official Portal](https://www.bian.org)
- [BIAN Confluence Docs](https://bian.atlassian.net/wiki)
- [BIAN API Help](https://portal.bian.org/dashboard/help/live-api)

For API support, contact: `api@bian.org`

## License

This tool is provided as-is for use with the BIAN Model API.

## Version History

### v1.0.0 (2024-02-25)
- Initial release
- Support for hierarchical data extraction
- JSON and CSV output formats
- JWT bearer token authentication
- Comprehensive logging

## Contributing

To extend or modify this tool:

1. Review the code structure in `bian_extractor.py`
2. Follow the existing patterns for API calls and data processing
3. Add appropriate logging statements
4. Test with sample data before committing
5. Update this README with any new features

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

---

**Last Updated:** February 25, 2024
**Tool Version:** 1.0.0
**BIAN Model Version:** 14.0.0+
