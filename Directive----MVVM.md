**Source**: [Killing it with Angular Directives; Structure and MVVM](http://toddmotto.com/killing-it-with-angular-directives-structure-and-mvvm/)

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

angular.module('uploadFile', uploadFile);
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

angular.module('uploadFile', uploadFile);
```