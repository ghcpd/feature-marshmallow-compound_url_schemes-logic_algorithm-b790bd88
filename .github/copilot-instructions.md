# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_validate.py::test_url_accepts_valid_file_urls[FILE:///C:/Users/test/file.txt] tests/test_validate.py::test_url_accepts_valid_file_urls[FILE:///] tests/test_validate.py::test_url_accepts_valid_file_urls[FILE:///home/user/documents/test.pdf] tests/test_validate.py::test_url_accepts_valid_file_urls[FILE:///tmp/test%20file.txt] tests/test_validate.py::test_url_accepts_valid_file_urls[FILE:///tmp/tmp1234] tests/test_validate.py::test_url_accepts_valid_file_urls[FILE://localhost/C:/Program%20Files/file.exe] tests/test_validate.py::test_url_accepts_valid_file_urls[FILE://localhost/] tests/test_validate.py::test_url_accepts_valid_file_urls[FILE://localhost/tmp/tmp1234] tests/test_validate.py::test_url_custom_scheme_case_insensitive -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
