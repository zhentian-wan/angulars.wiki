**Source**: [Killing it with Angular Directives; Structure and MVVM](http://toddmotto.com/killing-it-with-angular-directives-structure-and-mvvm/)

```
Highlights:

1. How to write a directive in good shape.
2. When use 'link' and 'controller'.
3. About controllerAs.
4. In link function call the functions in controller by $ctrl.
5. MVVM 
```

# Style

**_Bad_**:
```
function uploadFile(){

    return {
        restrict: 'E',
        scope: {},
        controller: function() {
            
        },
        controllerAs: 'vm',
        template: [
            '<div>',
            '</div>'
        ].join(''),
        link: function() {
            
        }
    }
}

angular.directive('uploadFile', uploadFile);
```

_**Recommend**_:

```
function uploadFile() {

    function uploadFileCtrl() {

    }

    function link() {

    }

    return {
        restrict: 'E',
        scope: {},
        controller: uploadFileCtrl,
        controllerAs: 'vm',
        template: [
            '<div>',
            '</div>'
        ].join(''),
        link: link
    }
}

angular.directive('uploadFile', uploadFile);
```

# Use 'link' or 'Controller' ?

Author of that article calls **controller (presentational layer)**, **link (DOM layer)** and **Service (business logic layer)**.

* **Controller**: When need to call API to fetch data (uploadFile).
* **Link**: DOM manipulation (Drag & drop).

Template:
```
// ...
template: [
  '<div>',
    '<input type="file" ng-model="vm.files">',
    '<button type="button" ng-change="vm.uploadFiles(vm.files);">',
    '<div class="drop-zone">Drop your files here!</div>',
  '</div>'
].join('')
// ...
```

The events for drag and drop in **link** function:
```
/**
 * @name link
 * @desc File Upload Link
 * @type {Function}
 */
function link($scope, $element, $attrs, $ctrl) {

  /**
   * @name drop
   * @desc Drop zone element
   * @type {Element}
   */
  var drop = $element.find('.drop-zone')[0];

  /**
   * @name onDrop
   * @desc Callback on "drop" event
   * @type {Function}
   * @param {Event} e Event passed in to grab files from
   */
  function onDrop(e) {
    if (e.dataTransfer && e.dataTransfer.files) {
      $ctrl.uploadFiles(e.dataTransfer.files);
      //Don't forget $scope.$apply();
      $scope.$apply();
    }
  }
  
  // events
  drop.addEventListener('drop', onDrop, false);

}
```

**controller**:
```
  function fileUploadCtrl(UploadService) {

    /**
     * @name files
     * @desc Contains all files passed in by the user
     * @type {Array}
     */
    var files = [];

    /**
     * @name uploadFiles
     * @desc Uploads our files
     * @type {Array}
     */
    function uploadFiles(files) {
      // hand off our files to a Service
      UploadService
      .uploadFiles(files)
      .then(function (response) {
        // success, we could get our file Object back
        // and render it in the View for the user
        // maybe some ng-repeat with a list of files inside
      }, function (reason) {
        // error stuff if not handled globally
      })
    }

    // exports
    this.files = files;
    this.uploadFiles = uploadFiles;

  }
```

* Author uses `this.file = files; this.uploadFiles = uploadFies;` to exports the function or variables.
* `$scope` should only be used when `$on, $watch`.
* `controllerAs: 'vm'` which I alias the Controller under `vm` (standing for ViewModel). Essentially instead of injecting `$scope`, the Controller binds itself to the `$scope` under our `vm` alias, essentially creating `$scope.vm`. I treat this as a Controller "**Class**" and we can dive into using the this keyword instead of **$scope**.
* inject`$ctrl` into link function, then use it to call the functions in controller.


# Recapping and MVVM (Model-View-ViewModel)
This approach allows the Controller to be used as a ViewModel, and to use the link function to properly deal with DOM manipulation whilst making easy work of communicating back to our Controller. The approach also promotes better separation of concerns, as well as separation of the code itself, such as breaking the functions out and assigning them, rather than nesting under another layer of code (such as inside an Object).