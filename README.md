# ADO.NET

## Edit delete details using ankhar tag
<a asp-action="Edit" asp-route-id="@item.DeptId">Edit</a> |
<a asp-action="Details" asp-route-id="@item.DeptId">Details</a> |
<a asp-action="Delete" asp-route-id="@item.DeptId">Delete</a>

## for pagination
install pagedlist.core.mvc

## display pop-up message 

controller :        TempData["ErrorMessage"] = "Employee not found!";
Index :           @TempData["SuccessMessage"]


<!-- Add jQuery (CDN) -->
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>

<!-- Button -->
<button id="btnShow" class="btn btn-primary">Click Me</button>

<script>
    $(document).ready(function () {
        $("#btnShow").click(function () {
            alert("This is a jQuery popup message!");
        });
    });
</script>
