### Step 1:
**Download the framework**

Download from [[here](http://www.jquery-steps.com/Download/CompiledSources)] and check the examples from [[here](http://www.jquery-steps.com/)]

### Step 2 
**Create file: stepsExample.mak (sun environment)**

Insert the following:
```
<style type="text/css">
</style>
<script type="text/javascript">
    function openWizardWindow(){
                $.ajax({
                          type: "GET",
                          url: '${h.url()}/admin/loadWizard',
                          contentType: "application/json; charset=utf-8",
                          data: { 'name':'pythonmercuryms.templates.test.wizardLoadingSegment' },
                          success: function(parameterdata) {
                              //Insert HTML code
                              //$( "#addAssignForm" ).html(parameterdata.expressionformtemplate);

                              var winHeight = 750; //Math.round(window.innerHeight * .50)
                              var winWidth = 1200;//Math.round(window.innerWidth * .50)

                              if ($("#addWizardForm").length){
                                  $("#addWizardForm").remove();
                              }
                              var newDiv = $(document.createElement('div'));

                              newDiv.html(parameterdata.dedwizardtemplate);
                              var DedicatedWizardDialog = newDiv.dialog({
                                  autoOpen: false,
                                  title: "${_('Wizard Example')}",
                                  height: winHeight,
                                  width: winWidth,
                                  modal: true,
                                  close: function() {
                                      //$('#globalExpForm')[0].reset();
                                      //form[ 0 ].reset();
                                      //allFields.removeClass( "ui-state-error" );
                                  }
                               });
                              DedicatedWizardDialog.data('rowId',1);
                              DedicatedWizardDialog.dialog( "open" );
                          },
                          error: function() {
                              alert("Error loaging Wizard")
                          },
                          complete: function() {
                          }
                     });
            }
</script>
<input id="clickMe" type="button" value="clickme" onclick="openWizardWindow();" />
```

### Step 3 
**Create wizardLoadingSegment.mak**
add the following:
```
<link href="${tg.url('/lib/css/jquery.steps.css')}" rel="stylesheet">
<script src="${tg.url('/lib/jquery-validation-1.17.0/dist/jquery.validate.js')}"></script>
<script src="${tg.url('/lib/js/jquery.steps.js')}"></script>
<style type="text/css">
</style>
<script type="text/javascript">
$(document).ready(function() {

    var form = $("#example-form");
    form.validate({
        errorPlacement: function errorPlacement(error, element) { element.before(error); },
        rules: {
            cname: {
                required: true,
                minlength: 2
            }
        },
        messages: {
            cname: {
                required: "<li>Please enter a name.</li>",
                minlength: "<li>Your name is not long enough.</li>"
            }
        }
    });
    form.children("div").steps({
        headerTag: "h3",
        bodyTag: "section",
        transitionEffect: "slideLeft",
        onStepChanging: function (event, currentIndex, newIndex)
        {
            form.validate().settings.ignore = ":disabled,:hidden";
            return form.valid();
        },
        onFinishing: function (event, currentIndex)
        {
            form.validate().settings.ignore = ":disabled";
            return form.valid();
        },
        onFinished: function (event, currentIndex)
        {
            $(this).closest('.ui-dialog-content').dialog('close');
            $.ajax({
                  type: "GET",
                  url: '${h.url()}/admin/saveWizard',
                  contentType: "application/json; charset=utf-8",
                  data: {'parameter1': $('#cname').val(),'parameter2':$('#password').val()},
                  success: function(parameterdata) {


                  },
                  error: function() {
                     $.alert("Error al guardar el Monitoreo Dedicado", { autoClose:false,});
                  },
                  complete: function() {
                  }
             });
        }
    });

});

</script>

<div id="addWizardForm" title="${_('Filter')} 01">
    <form id="example-form" action="#">
        <div>
        <h3>Account</h3>
        <section>
            <label for="cname">Name</label>
            <em>*</em><input id="cname" name="name" size="25" class="required" minlength="2" />
            <label for="password">Password *</label>
            <input id="password" name="password" type="text" class="required">
            <label for="confirm">Confirm Password *</label>
            <input id="confirm" name="confirm" type="text" class="required">
            <p>(*) Mandatory</p>
        </section>
        <h3>Profile</h3>
        <section>
            <label for="name">First name *</label>
            <input id="name" name="name" type="text" class="required">
            <label for="surname">Last name *</label>
            <input id="surname" name="surname" type="text" class="required">
            <label for="email">Email *</label>
            <input id="email" name="email" type="text" class="required email">
            <label for="address">Address</label>
            <input id="address" name="address" type="text">
            <p>(*) Mandatory</p>
        </section>
        <h3>Hints</h3>
        <section>
            <ul>
                <li>Foo</li>
                <li>Bar</li>
                <li>Foobar</li>
            </ul>
        </section>
        <h3>Finish</h3>
        <section>
            <input id="acceptTerms" name="acceptTerms" type="checkbox" class="required"> <label for="acceptTerms">I agree with the Terms and Conditions.</label>
        </section>
        </div>
    </form>
</div>
```

### Step 4 
**Add the following to root, test... etc (pick a controller)**
```
    @expose('pythonmercuryms.templates.test.stepsExample')
    def stepsExample(self, **kw):
        return dict(user=request.identity["repoze.who.userid"])


    @expose('json')
    def loadWizard(self, **kw):
        list = []
        dedwizardtemplate = render_template(
            {"list": list, "parameter1": 'something'}, "mako", kw['name'])
        return dict(dedwizardtemplate=dedwizardtemplate)
    @expose('json')
    def saveWizard(self, **kw):
        rows = []
        print(kw['parameter1'])
        print(kw['parameter2'])
        print(kw['endDate'])       
        return dict(rows=rows)
```
### Step 5
### Step 6 
**Add the route to master.mak**
```
<button onclick="openTab('${_('Steps Example')}','${h.url()}/test/stepsExample/')" title="Listener">${_('Steps Example')}</button>
```