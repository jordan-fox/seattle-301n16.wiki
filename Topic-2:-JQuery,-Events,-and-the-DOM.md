1. JavaScript and jQuery book by Jon Duckett pages 293-301, 306-331 and 354-357
2. https://www.codefellows.org/blog/6-reasons-for-pair-programming/
3. JavaScript and jQuery book by Jon Duckett pages 332-335
4. JavaScript and jQuery book by Jon Duckett pages 302-305
--------------------------------------------------------------------------
JQUERY
* Looping: jquery allows you to update multiple elements using one method instead of having to loop through the code like you would in javascript.
> $('li em').addClass('seasonal');
> $('li.hot').addClass('favorite');
* Chaining: By adding dot notation you can use multiple methods at once on the same selection of elements.
> $'li[id!="one"]').hide().delay(500).fadeIn(1400);
* Attribute values: .attr() is a method that can set a specific attribute and its value.
> $('li#one').attr('id');
* .removeAttr() allows you to remove an attribute and its value.
> $('li#one').removeAttr('id');
* .addClass() adds a new value to an existing value of the class attribute. It DOES NOT overwrite the existing value.
> $('li.hot').addClass('favorite');
* .removeClass() removes the specified value from the class attribute but leaves any other class names within the attribute intact.
> $('li#three').removeClass('hot');

