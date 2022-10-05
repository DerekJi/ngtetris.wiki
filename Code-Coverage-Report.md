## Generate Code Coverage Report

Run the command `ng test --browsers=ChromeHeadless --watch=false --code-coverage` or, `npm run test:prod`, you'll find the coverage files from the folder './coverage/'

> 'test:prod' is a custom command built in `package.json`.

## Support `lcov`

The default formats of coverage report are HTML or text-summary, which is defined in `karma.config.js`. 

```javascript
    coverageReporter: {
      dir: require('path').join(__dirname, './coverage/ngtetris'),
      subdir: '.',
      reporters: [
        { type: 'html' },
        { type: 'text-summary' }
      ]
    },
```

Instead, `lcov` is the option for CodeCov. So we need to add it.

```javascript
    coverageReporter: {
      dir: require('path').join(__dirname, './coverage/ngtetris'),
      subdir: '.',
      reporters: [
        { type: 'html' },
        { type: 'text-summary' },
        { type: 'lcovonly' },
      ]
    },
```

With this new option, you'll find a new file **lcov.info** from the folder `./coverage`

## Pipeline

Add a new step into the pipeline yaml file, so that coverage report could be uploaded to CodeCov
```yaml
    - name: Upload coverage reports to Codecov
      run: |
        # Replace `linux` below with the appropriate OS
        # Options are `alpine`, `linux`, `macos`, `windows`
        curl -Os https://uploader.codecov.io/latest/linux/codecov
        chmod +x codecov
        ./codecov -t ${CODECOV_TOKEN}
```

or, use the official Codecov github action from the marketplace
```yaml
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v1
      with:
        token: ${{ secrets.YOUR_SECRET_TOKEN }}
```

> As this is a public repository, token is not necessary.

## CodeCov Setup

1. Sign up using Github account: https://app.codecov.io/
2. Follow the instructions and select the github repository you're working on.
3. Copy and use the token from the settings tab of the CodeCov repository
4. Copy the CodeCov badge to README.md
![image](https://user-images.githubusercontent.com/33775203/194063359-6700c2b0-99c2-4cd0-baa3-73f4a0c85143.png)

---
## References
* https://www.freecodecamp.org/news/how-to-generate-code-coverage-report-with-codecov-and-github-actions/
* https://docs.codecov.com/docs
* https://stackoverflow.com/questions/65450932/codecov-github-actions-and-angular-11-no-coverage-report-found