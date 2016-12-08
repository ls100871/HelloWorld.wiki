Welcome to the HelloWorld wiki!

// Code Review
// -----------
// - Why
//     * Reduce Bug
//     * Enhance Readability
//     * Knowledge Sharing
//     * Developer Growth
// 
// - What to Review: Architecture / Design
//     * Keep it simple 
//         . One method should do one thing and one thing only
//         . Put only closely related functions into one file.
//     * No copy-paste & duplicate code: refactor instead
//     * Efficiency: keep it fast without scarifying readability
//     * Minimum Dependency
//         . The most important thing for large scale software design 
//         . Each .h file should only include other .h required by the .h itself. It should not include another .h for the .c file
//         . Avoid packing (include) multiple .h files into a big .h so that it is simple to include in other files. It creates unnecessary dependencies. 
//     * Global variables
//         . Avoid if possible
//         . Encapsulate them: Wrap them in C file and only expose methods to access them
// 
// 
// - Bad code examples
// 
//     * file abc.h (packing of header files)
//     // #include “a.h”
//     // #include “b.h”
//     // #include “c.h”
// 
// 
//     * file x.h (unnecessary inclusion of another header file)
//     // #include “a.h” // only needed in x.c
// 
//     * file state.h ([[song: what's wrong here? do you mean that the name implies it should not be a global variable?]])
//     // extern int current_state; 
// 
// 
// - What to review: Style
//     * Comments
//         . Each public method should have documentation string [[song: do you mean doxygen-style of comments?]]
//         . Prefer self-documenting code than comments
//         . Add comments when it enhances readability 
//     * Number of arguments
//         . If more than 4, refactor or pass in a structure pointer [[song: maybe only used as a preference, but not strictly enforced?]]
//     * Commented code: Remove them! [[song: maybe allow some exceptions?]]
// 
// - What to review: Test [[song: agree with all of them in principle, but in reality there would be exceptions]]
//     * Test every none-trivial function 
//     * Test for each bug fix
//     * Should cover all logic branches
//     * If you find hard to write test, it implies the code design is wrong. Refactor.
// 
// - How to review
//     * Follow github work flow
//     * Cut a branch for any new development [[song: do you mean "create" a branch?]]
//     * Work on the new branch (for less than 200 lines of code) 
//     * Push to github and create Pull request
//     * Invite peers to review
//     * Discussion, modification until it is satisfied by the peer, who has to type LGTM in the comment [[song: no formal "approval" available on github workflow?]]
//     * Merge the branch to master

// Sample file using the Google C++ coding standard.
//
// http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml
//
// General rules:
//   - Indents are two spaces. [[song: I prefer 4 spaces]] No tabs should be used anywhere.
//   - Each line must be at most 80 characters long. [[song: I do not think this is important and I typically use 132 chars, but I do not mind having this smaller restriction if you like.]]
//   - Comments can be // or /* but // is most commonly used. [[song: agree, '/*' has nesting issues]]
//   - File names should be lower_case.c or lower-case.c [[song: I prefer the latter because you do not need the shift key for '-'; we have no choice for the coding itself since '-' is not allowed, but for filenames we can use '-' and it's better.]]
//
// Note: The Google C++ coding standard is a C++ coding standard. There are
// aspects specific to C that the coding standard does not specify, and these
// exceptions are noted below.

#include <stdlib.h>
#include <stdbool.h>

// For macros, use ALL_CAPS separated by underscore:
#define FLAG_FOO 0x0

// If a macro's replacement is not just a literal, enclose it in parentheses: [[song: this is critical]]
#define FLAG_BAZ (0x1 << 3)

// For constants, use k followed by PascalCase:
const int kStateFoo = 0;

// Type names should be PascalCase.
// Note: the Google coding standard does not specify how to format a struct
// name that has not been typedef-ed. I am following the lower_case separated
// by underscores format for now but this can be changed later.
typedef struct linked_list LinkedList; // [[song: I somehow prefer linked_list_t]]

// Enum values can either look like macros:
typedef enum {
  MODE_FOO,
  MODE_BAR,
  MODE_BAZ,
  MODE_QUX
} Mode;

// or they can look like contants:
typedef enum {
  kStateFoo,
  kStateBar,
  kStateBaz,
  kStateQux
} State;

// Names of members of structs are lower_case and separated by underscores:
typedef struct sample {
  int first_field;
  bool second_field;
  Mode mode;
  State state;
  struct sample *next;
} Sample;

// Function names are PascalCase. Opening braces come at the end of the last
// line for the function declaration rather than on the next line.
//
// [[song: I've been using the style of next-line-brace for function and same-line-brace for statements such as for-loop,
// if-then-else, etc.]]
//
bool SampleEqual(Sample *self, Sample *other) {
  // Local variables are lower_case and separated by underscores.
  if (self == NULL && other == NULL) {
    return true;
  }

  if (self == NULL || other == NULL) {
    return false;
  }

  // For statements that span multiple lines, break after the logical operator
  // and align each line with the start of the first line.
  if (self->first_field == other->first_field &&
      self->second_field == other->second_field &&
      self->state == other->state &&
      self->mode == other->mode &&
      self->next == other->next) {
    return true;
  }
  // If the previous block ends with a return (or break or continue), do not
  // follow it with an else.
  return false;
}

// For function declarations that span multiple lines, then align subsequent
// lines with the first parameter.
// [[song: I've been using camel style for function arguments and I think it helps without negative side-effects; adopt it if no
// objection]]
// here is an example with a few style I recommend or prefer:
//  - camel-style function-arguments with explict type indication:
//  - _t type
//  - next-line brace for function implementation
// sample_t *SampleNew(int firstField,
                  bool secondField,
                  mode_t mode,
                  state_t state,
                  sample_t *next)
// {
Sample *SampleNew(int first_field,
                  bool second_field,
                  Mode mode,
                  State state,
                  Sample *next) {
  Sample *sample = (Sample *) malloc(sizeof(*sample));
  if (sample == NULL) {
    return NULL;
  }

  memset(sample, 0, sizeof(sample));
  sample->first_field = first_field;
  sample->second_field = second_field;
  sample->mode = mode;
  sample->state = state;
  sample->next = next;
  return sample;
}

Sample *SampleClone(Sample *sample) {
  if (sample == NULL) {
    return NULL;
  }
  // For function calls that span multiple lines, align each subsequent line.
  return SampleNew(sample->first_field,
                   sample->second_field,
                   sample->mode,
                   sample->state,
                   sample->next);
}

// For function declarations (and function calls) where you cannot fit
// the parameters with the first after the opening parentheses, then align
// the parameters indented four spaces on the next line:
static void SampleDoSomethingWithALongName(
    Sample *sample,
    int parameter_with_a_long_name,
    bool another_parameter,
    int another_parameter) {
  if (sample == NULL) {
    return;
  }

  // else and else if comes after the previous closing brace and not on the
  // next line.
  bool local_variable;
  if (parameter_with_a_long_name == kStateFoo) {
    local_variable = true;
  } else {
  // [[song: I have been having the following style for reasons I do not remember, but I do not have a strong opinon here]]
  // if (xxx) {
  //     xxx
  // }
  // else { [[song: i.e., next-line else]]
  //     xxx
  // }
    local_variable = false;
  }
  sample->first_parameter += another_parameter;
  sample->second_parameter |= local_variable;
}
