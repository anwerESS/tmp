Je te conseille d'ajouter un commentaire dans Jira en anglais, avec ta capture Nexus en pièce jointe pour tracer ta vérification.

### Commentaire Jira

**Update – 28/12/2026 – Temporary solution implemented**

Following our discussions with the WAS RUN team, a temporary solution has been implemented to address the artifact upload issue in Nexus.

A dedicated MasterDeploy job (`UPLOAD_ARTIFACT_TO_NEXUS`) has been created and successfully tested by the WAS RUN team.

I have also checked the Nexus repository and confirmed that the artifact has been successfully uploaded with the expected version and classifier.

**Validation details**

- Repository: MDB
- Artifact: `mdbcore-0.98-binary.war`
- Version: 0.98
- Size: 400.43 MB
- Upload date: 28/12/2026
- Upload status: Successful

The WAS RUN team has also confirmed that the version is available in the ROLLOUT job.

**Next steps**

- Validate the end-to-end process during the next delivery.
- Continue the migration to JFrog Artifactory, as Nexus is scheduled for decommissioning.

The temporary solution is now available while the migration to JFrog is in progress.

---

### Réponse au mail de Guru (Répondre à tous)

Hi Guru,

Thanks for setting up the new job and testing it.

I've also checked Nexus on my side and can confirm that version 0.98 has been successfully uploaded and is available in the MDB repository.

We'll validate the end-to-end process during the next delivery.

Thanks again for your support.

Best regards,  
Anouar

---

**Mon conseil en tant que responsable technique** — garde la Jira en **In Progress**, puisque la solution temporaire est opérationnelle, mais que l'objectif principal reste la migration vers JFrog.

Attention également à la distinction entre **uploaded** et **deployed**. Ta capture confirme la publication dans Nexus, mais pas encore le déploiement sur le serveur applicatif WAS.
