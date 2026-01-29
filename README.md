# Snowflake & dbt Projects setup
## Links
- https://medium.com/tech-with-abhishek/advanced-ci-cd-for-dbt-snowflake-with-github-actions-665b599fabf9
- https://medium.com/@lucasrbarbosa/snowflake-data-platform-episode-ii-deep-dive-dbt-projects-with-github-actions-on-snowflake-615126a6fc35


## Prerequisites
### Snowflake CLI
Follow the instructions from the Snowflake documentation:
https://docs.snowflake.com/en/developer-guide/snowflake-cli/installation/installation

** Download the .deb package (find the latest version on Snowflake docs)**
```wget https://sfc-repo.snowflakecomputing.com/snowflake-cli/linux_x86_64/3.2.1/snowflake-cli-3.2.1.x86_64.deb```

**Install with apt**
```sudo apt install ./snowflake-cli-3.2.1.x86_64.deb```

**Verify installation**
```snow --help```

### dbt Core