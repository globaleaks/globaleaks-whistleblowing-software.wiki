# Handling Questionnare Serialization, Versioning, and Distribution

As part of efforts to handle import/export, distribution, and versioning of questionnaire data, I've come up with this potential schema to represent changesets to documents. This page in general talks about the behavior and defines the elements more in-depth


## Example Document
    {
        ## Versionning for the JSON document format
        "questionnaire_schema": 1,

        ## The Document UUID stays the same through the life of questionnare (mandatory)
        "questionnaire_uuid": "953617f2-9d01-4ee4-88b3-1c4430f6fd81",

        ## Changeset UUID - refers to THIS set of changes.
        "changeset_uuid": "b5170bcd-0ffd-4469-93e0-14bc6029812a",

        ## Updates - Defines what changeset UUID this document builds off of
        "updates": "c69d1176-60c2-487f-981c-65d5fb57556d",

        ## Diverges - If this a variation of a different document, it can diverge
        ##            from a that document. The document can pull updates from the original
        ##            or it's branch (DISCUSS; this also means we need merges)
        diverges: null,

        ## Merges - If at some point a divergence runs into a conflict (same question edited),
        ##          or a diverged document unifies with it's original, a merge combines the two
        ##          ends, the exact logic is TBD. Normally a list of elements
        merges: null

        ## Questionnare Title.
        "title": "Feedback for GlobaLeak Developers",

        ## Description
        "description": "Sample questionnare for feedback to the GlobaLeaks developers",

        ## When was this questionnare published?
        "timestamp": 1524358227,

        ## What was the base language of this questionnare?
        "base_language": "en_US",

        ## Changeset of how the questions changed from the last revision
        "question_changeset": [
            {
                ## Refers to the UUID of each question which stays the same; new questions get this UUID
                "question_uuid": "070c0d69-35ba-4d1a-bbca-a71363b29a50",

                ## Actions. Valid actions are add, remove, or change
                "action": "add",

                ## Question Text as defined in the base language.
                "question_text": "How would you rate your experience with the platform good or bad",

                ## Question Answer Type; basically how does this show up, we need to define the answer types
                "question_answer_type": "radial_selection",

                ## Like before, answers are also changesetted. This is mostly identical except for order, which
                ## is the way they should show up in the UI (from top to bottom).
                "answer_changeset": [
                    {
                        "answer_uuid": "557603dd-a8ab-45b9-bdf5-7080dced0fec",
                        "action": "add",
                        "order": 1,
                        "value": "Good!"
                    },
                    {
                        "answer_uuid": "765b71cf-4f29-49a8-a570-5ff6eb16b9a8",
                        "action": "add",
                        "order": 2,
                        "value": "Bad!"
                    }
                ]
            },
            ## Another example of adding with a freeform text field
            {
                "question_uuid": "08b81336-e3c9-4870-8c62-59ede9533b75",
                "action": "add",
                "question_text": "How would you rate your experience with the platform good or bad",
                "question_answer_type": "freeform_text"
            },

            ## In this case, we're changing the text of a question, which changes the translation base string
            {
                "question_uuid": "f91b3ba4-db43-46b7-81c8-e449571e6689",
                "action": "change",
                "question_text": "Have you felt that using GL was intuitive?"
            },

            ## Question meets the grim reaper. Historical data is saved in each GL instance, and can be queried via the UUID if necessary.
            {
                "question_uuid": "1c3d8948-d7f9-45c9-b44b-baac0d9c93c2",
                "action": "remove"
            }
        ],

        ## Translations are contained in this block. They can be published seperately, or as part of the changeset.
        "translations": [
            {
                "language": "es_ES",
                "translation_blocks": [
                    {
                        "string_uuid": "070c0d69-35ba-4d1a-bbca-a71363b29a50",
                        "translated_string": "¿Cómo calificaría su experiencia con la plataforma como buena o mala?"
                    },
                    {
                        "string_uuid": "070c0d69-35ba-4d1a-bbca-a71363b29a50",
                        "translated_string": "Beuno!"
                    },
                    {
                        "string_uuid": "765b71cf-4f29-49a8-a570-5ff6eb16b9a8",
                        "translated_string": "Malo!"
                    }
                ]
            }
        ],
        ## Changelog entry
        "changelog_entry": "Added new question referring to GlobaLeaks experience, fixed typo, and deleted a stupid question"
    }