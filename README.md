# Prevent-User-Deletion-ServiceNow
Objective

To prevent deletion of users who are assigned to incidents using a Business Rule.

Steps Performed

Created test users (kiran123, ajaykumar)

Created incident assigned to kiran123

Created Business Rule on User table (Before Delete)

Tested deletion:

Assigned user → Deletion blocked

Unassigned user → Deleted successfully

Business Rule Script
(function executeRule(current, previous) {

    var gr = new GlideRecord('incident');
    gr.addQuery('assigned_to', current.sys_id);
    gr.query();

    if (gr.hasNext()) {
        gs.addErrorMessage("User cannot be deleted because they are assigned to an incident.");
        current.setAbortAction(true);
    }

})(current, previous);
