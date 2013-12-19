To develop on this jQuery plugin fork the code and start making pull requests. But I expect the pull requests in a specific format.

## Pull Request Format

Pull Requests should ...
* ... fulfill the [[Definition of Done]].
* ... conform to the projects [[Code format]]
* ... do not contain any changes in paths which contain the path '_dist_' or '_generated_', although they are in the repository. They only get updated in the repository when a release is done. This makes changes in the code much clearer.

## Compiling
Grunt is used for compiling the code. Following task definitions exist.

### (default) 
To compile the code fully just run 'grunt'. It generates the templates and commands, minified versions, copies the src versions to the dist folder.

### dev
This target only generates the templates and commands. This is useful during development.

## During development
Development is done with the file '_index-dev.html_'. In the long run a livereload version is thinkable. This is also the file where I test pull requests.

## Testing
For testing Qunit is used.